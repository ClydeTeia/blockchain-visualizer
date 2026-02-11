<script setup lang="ts">
import { ref, computed, reactive, nextTick } from 'vue';
import { Block, Blockchain } from './blockchain';

const blockchain = reactive(new Blockchain());
const newBlockData = ref('');
const difficulty = ref(2);
const isMining = ref(false);
const miningStatus = ref('');
const minedBlockIndex = ref<number | null>(null);

// --- CASCADING VALIDITY LOGIC ---
const blockStatus = computed(() => {
  const statuses = [];
  let chainBroken = false;

  for (let i = 0; i < blockchain.chain.length; i++) {
    const current = blockchain.chain[i]!;
    let isValid = true;

    // 1. Proof of Work Check (Skipped for Genesis Block at index 0)
    // We only check if the block meets the difficulty that was set globally
    if (i > 0) {
      const target = Array(difficulty.value + 1).join('0');
      if (current.hash.substring(0, difficulty.value) !== target) {
        isValid = false;
      }
    }

    // 2. Link Integrity Check
    if (i > 0) {
      const previous = blockchain.chain[i - 1]!;
      if (current.previousHash !== previous.hash) {
        isValid = false;
      }
    }

    // 3. Data Integrity Check
    if (current.hash !== current.calculateHash()) {
      isValid = false;
    }

    // 4. Domino Effect
    if (chainBroken) isValid = false;
    if (!isValid) chainBroken = true;
    statuses.push(isValid);
  }
  return statuses;
});

const isGlobalValid = computed(() => !blockStatus.value.includes(false));

// --- ASYNC MINING ---
const mineNewBlock = async () => {
  if (!newBlockData.value) return;

  isMining.value = true;
  miningStatus.value = 'Initializing...';
  
  // 1. Create the raw block
  const rawBlock = new Block(
    blockchain.chain.length,
    Date.now(),
    newBlockData.value
  );
  
  // 2. Link it
  rawBlock.previousHash = blockchain.getLatestBlock().hash;
  
  // 3. Push to chain. This converts it to a Proxy inside the array.
  blockchain.chain.push(rawBlock);
  
  // 4. CRITICAL FIX: Retrieve the REACTIVE PROXY from the array
  // We must mutate *this* object for Vue to see the changes.
  const blockToMine = blockchain.chain[blockchain.chain.length - 1]!;
  
  minedBlockIndex.value = blockToMine.index;

  const target = Array(difficulty.value + 1).join('0');
  const sleep = (ms: number) => new Promise(r => setTimeout(r, ms));
  let start = performance.now();

  miningStatus.value = 'Mining...';

  // 5. Mine using the Reactive Proxy
  // We use a loop that yields to the UI every 500 nonces
  while (blockToMine.hash.substring(0, difficulty.value) !== target) {
    blockToMine.nonce++;
    blockToMine.hash = blockToMine.calculateHash();
    
    // Pause briefly to let the UI update (critical for Level 4 which takes time)
    if (blockToMine.nonce % 500 === 0) {
      await nextTick(); // Wait for Vue to render
      await sleep(5);   // Release main thread
    }
  }

  let duration = ((performance.now() - start) / 1000).toFixed(2);
  miningStatus.value = `Mined in ${duration}s`;
  newBlockData.value = '';
  isMining.value = false;
  
  setTimeout(() => { minedBlockIndex.value = null; }, 2000);
};

// --- REAL-TIME TAMPERING ---
const updateBlockData = (block: Block, event: Event) => {
  const target = event.target as HTMLInputElement;
  block.data = target.value;
  block.hash = block.calculateHash();
};
</script>

<template>
  <div class="app-container">
    
    <header :class="['status-bar', isGlobalValid ? 'status-valid' : 'status-invalid']">
      <div class="status-content">
        <div class="brand">
          <span class="logo-icon">🔗</span>
          <h1>Block Chain Visualizer</h1>
        </div>
        <div class="status-badge">
          <span class="status-dot"></span>
          <span class="status-text">{{ isGlobalValid ? 'SECURE' : 'BROKEN' }}</span>
        </div>
      </div>
    </header>

    <main>
      <div class="controls-card">
        <div class="control-header">
          <h2>New Transaction</h2>
          <span class="difficulty-label">Difficulty: {{ difficulty }}</span>
        </div>

        <div class="control-body">
          <div class="input-group">
            <label>Difficulty Level</label>
            <div class="select-wrapper">
              <select v-model="difficulty" :disabled="isMining">
                <option :value="1">Level 1 (Instant)</option>
                <option :value="2">Level 2 (Normal)</option>
                <option :value="3">Level 3 (Hard)</option>
                <option :value="4">Level 4 (Expert)</option>
              </select>
              <span class="select-arrow">▼</span>
            </div>
          </div>
          
          <div class="input-group">
            <label>Data</label>
            <input 
              v-model="newBlockData" 
              placeholder="e.g. Alice sends 5 BTC" 
              :disabled="isMining"
              @keyup.enter="mineNewBlock"
            />
          </div>

          <div class="action-row">
            <button 
              @click="mineNewBlock" 
              :disabled="isMining || !newBlockData"
              class="mine-btn"
              :class="{ 'btn-loading': isMining }"
            >
              <span v-if="isMining" class="spinner"></span>
              {{ isMining ? 'MINING BLOCK...' : 'ADD BLOCK' }}
            </button>
            
            <div class="mining-feedback" v-if="miningStatus">
              {{ miningStatus }}
            </div>
          </div>
        </div>
      </div>

      <div class="chain-wrapper">
        <transition-group name="list">
          <div v-for="(block, index) in blockchain.chain" :key="block.index" class="block-container">
            
            <div v-if="index > 0" class="chain-link">
              <div class="link-line" :class="{ 'line-broken': !blockStatus[index] }"></div>
              <div class="link-icon" :class="{ 'icon-broken': !blockStatus[index] }">↓</div>
            </div>

            <div 
              class="block-card" 
              :class="{ 
                'card-valid': blockStatus[index], 
                'card-invalid': !blockStatus[index],
                'mining-pulse': isMining && index === minedBlockIndex
              }"
            >
              <div class="card-header">
                <div class="block-meta">
                  <span class="block-title">BLOCK #{{ block.index }}</span>
                  <span class="timestamp">{{ new Date(block.timestamp).toLocaleTimeString() }}</span>
                </div>
                <div class="nonce-badge">
                  Nonce: {{ block.nonce }}
                </div>
              </div>

              <div class="card-body">
                <div class="field-group">
                  <label>DATA</label>
                  <input 
                    class="data-input"
                    :value="block.data" 
                    @input="updateBlockData(block, $event)"
                    :disabled="isMining"
                  />
                </div>

                <div class="field-group">
                  <label>PREVIOUS HASH</label>
                  <div class="hash-display" 
                       :class="{ 'hash-error': index > 0 && block.previousHash !== blockchain.chain[index-1]!.hash }">
                    {{ block.previousHash.substring(0, 20) }}...
                  </div>
                </div>

                <div class="field-group">
                  <label>CURRENT HASH</label>
                  <div class="hash-display">
                    <span 
                      class="hash-prefix" 
                      :class="{'prefix-error': !blockStatus[index]}"
                      v-if="index > 0"
                    >
                        {{ block.hash.substring(0, difficulty) }}
                    </span>
                    {{ block.hash.substring(index > 0 ? difficulty : 0, 20) }}...
                  </div>
                </div>
              </div>
              
              <div class="card-footer" :class="blockStatus[index] ? 'footer-valid' : 'footer-invalid'">
                {{ blockStatus[index] ? 'VERIFIED' : 'INVALID' }}
              </div>
            </div>
          </div>
        </transition-group>
      </div>
    </main>
  </div>
</template>

<style>
/* --- 1. MODERN RESET & VARS --- */
:root {
  --bg-color: #f0f2f5;
  --text-primary: #1a202c;
  --text-secondary: #718096;
  --card-bg: #ffffff;
  
  --primary: #3182ce;
  --primary-hover: #2b6cb0;
  
  --success: #38a169;
  --success-bg: #f0fff4;
  --danger: #e53e3e;
  --danger-bg: #fff5f5;
  
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  
  --radius: 12px;
}

* {
  box-sizing: border-box; /* Critical for correct input sizing */
}

body {
  background-color: var(--bg-color);
  color: var(--text-primary);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  margin: 0;
  padding: 0;
}

/* --- 2. LAYOUT --- */
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  width: 100%;
}

main {
  width: 100%;
  max-width: 600px;
  margin: 0 auto;
  padding: 1rem;
  display: flex; /* Flex helps center children */
  flex-direction: column;
  align-items: center; /* Centers cards horizontally */
}

/* --- 3. GLASS HEADER --- */
.status-bar {
  position: sticky;
  top: 0;
  z-index: 100;
  width: 100%;
  padding: 0.75rem 1rem;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(0,0,0,0.05);
}

.status-content {
  max-width: 600px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand { display: flex; align-items: center; gap: 0.5rem; }
.brand h1 { font-size: 1.1rem; font-weight: 800; margin: 0; color: var(--text-primary); }
.logo-icon { font-size: 1.2rem; }

.status-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 0.8rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
}
.status-dot { width: 8px; height: 8px; border-radius: 50%; background-color: currentColor; }

/* Header States */
.status-valid .status-badge { background: var(--success-bg); color: var(--success); border: 1px solid var(--success); }
.status-invalid .status-badge { background: var(--danger-bg); color: var(--danger); border: 1px solid var(--danger); }

/* --- 4. CONTROLS CARD --- */
.controls-card {
  width: 100%; /* Full width of main container */
  background: var(--card-bg);
  border-radius: var(--radius);
  padding: 1.25rem;
  box-shadow: var(--shadow-md);
  margin-top: 1rem;
  margin-bottom: 2rem;
  border: 1px solid rgba(0,0,0,0.05);
}

.control-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.25rem;
}

.control-header h2 { font-size: 1rem; font-weight: 700; margin: 0; }

.difficulty-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  background: #edf2f7;
  padding: 2px 8px;
  border-radius: 4px;
}

.control-body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.input-group {
  width: 100%;
}

.input-group label {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 0.4rem;
  text-transform: uppercase;
}

/* INPUTS & SELECTS */
input, select {
  width: 100%; /* Force full width */
  padding: 0.8rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 1rem; /* 16px prevents zoom on iOS */
  background: #fff;
  color: var(--text-primary);
  appearance: none;
  height: 48px; /* Touch-friendly height */
}

input:focus, select:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(49, 130, 206, 0.1);
}

.select-wrapper { position: relative; width: 100%; }
.select-arrow {
  position: absolute;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.7rem;
  pointer-events: none;
  color: var(--text-secondary);
}

.action-row {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.mine-btn {
  width: 100%;
  height: 48px;
  background: var(--primary);
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 700;
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.2s;
}

.mine-btn:disabled { background: #cbd5e0; cursor: not-allowed; }

.mining-feedback {
  text-align: center;
  font-size: 0.85rem;
  color: var(--primary);
  font-weight: 600;
}

/* --- 5. BLOCKCHAIN VISUALIZATION --- */
.chain-wrapper {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.block-container {
  width: 100%; /* Ensure card takes full width of container */
  max-width: 600px;
}

/* Arrows */
.chain-link {
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 30px;
  justify-content: center;
}
.link-line { width: 2px; height: 100%; background: #cbd5e0; }
.link-icon { color: #cbd5e0; font-size: 1.2rem; margin-top: -5px; }
.line-broken { background: var(--danger); }
.icon-broken { color: var(--danger); }

/* Card Design */
.block-card {
  width: 100%;
  background: var(--card-bg);
  border-radius: var(--radius);
  box-shadow: var(--shadow-sm);
  border: 1px solid rgba(0,0,0,0.05);
  overflow: hidden;
  transition: all 0.3s;
}

.card-header {
  padding: 1rem;
  background: #f7fafc;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #edf2f7;
}

.block-title { font-weight: 800; font-size: 0.9rem; color: var(--text-primary); }
.timestamp { font-size: 0.7rem; color: var(--text-secondary); display: block; }
.nonce-badge { font-size: 0.7rem; font-weight: 700; color: var(--primary); background: #ebf8ff; padding: 4px 8px; border-radius: 6px; }

.card-body { padding: 1rem; }
.field-group { margin-bottom: 1rem; }

.hash-display {
  font-family: 'Roboto Mono', monospace;
  font-size: 0.8rem; /* Smaller font for mobile hashes */
  background: #f7fafc;
  padding: 0.6rem;
  border-radius: 6px;
  border: 1px solid #edf2f7;
  word-break: break-all; /* Critical for mobile: breaks long hashes */
  color: #4a5568;
}

.hash-prefix { color: var(--success); font-weight: bold; }
.prefix-error { color: var(--danger); }
.hash-error { background: var(--danger-bg); color: var(--danger); border-color: var(--danger); }

.card-footer {
  padding: 0.5rem;
  text-align: center;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 1px;
}
.footer-valid { background: var(--success); color: white; }
.footer-invalid { background: var(--danger); color: white; }

/* States */
.card-invalid { border-color: var(--danger); animation: shake 0.4s ease-in-out; }
.mining-pulse { box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.4); border-color: var(--primary); }

/* --- 6. ANIMATIONS & MEDIA QUERIES --- */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-4px); }
  75% { transform: translateX(4px); }
}

.spinner {
  width: 16px; height: 16px;
  border: 2px solid rgba(255,255,255,0.3); border-top-color: #fff;
  border-radius: 50%; animation: spin 1s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.list-enter-active, .list-leave-active { transition: all 0.5s ease; }
.list-enter-from, .list-leave-to { opacity: 0; transform: translateY(20px); }

/* DESKTOP LAYOUT (Overrides for bigger screens) */
@media (min-width: 768px) {
  main { max-width: 700px; padding: 2rem; }
  
  .control-body {
    display: grid;
    grid-template-columns: 1fr 2fr;
    align-items: start;
    gap: 1.5rem;
  }
  
  .action-row {
    grid-column: 2;
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
  }
  
  .mine-btn { width: auto; padding: 0 2rem; }
}
</style>