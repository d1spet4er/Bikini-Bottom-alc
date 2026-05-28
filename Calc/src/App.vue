<template>
  <div class="spongebob-app">
    <!-- Пузырьки снизу вверх -->
    <div class="bubble" v-for="i in 45" :key="i" :style="{
      left: Math.random() * 100 + '%',
      width: (Math.random() * 18 + 6) + 'px',
      height: (Math.random() * 18 + 6) + 'px',
      animationDuration: (Math.random() * 4 + 2.5) + 's',
      animationDelay: (Math.random() * 10) + 's'
    }"></div>

    <!-- ЭКРАН ВЫБОРА ПЕРСОНАЖА -->
    <div v-if="!selectedCharacter" class="character-select">
      <div class="select-card">
        <div class="pineapple">🍍</div>
        <h1>Who's gonna calculate?</h1>
        <p class="sub">Choose your favorite Bikini Bottom citizen!</p>
        
        <div class="characters-grid">
          <div class="character" @click="selectCharacter('spongebob')">
            <div class="char-emoji">🧽</div>
            <h3>SpongeBob</h3>
            <p>Ready to work!</p>
          </div>
          <div class="character" @click="selectCharacter('patrick')">
            <div class="char-emoji">⭐</div>
            <h3>Patrick</h3>
            <p>Is mayonnaise an instrument?</p>
          </div>
          <div class="character" @click="selectCharacter('squidward')">
            <div class="char-emoji">🐙</div>
            <h3>Squidward</h3>
            <p>Oh bother...</p>
          </div>
          <div class="character" @click="selectCharacter('mrkrabs')">
            <div class="char-emoji">🦀</div>
            <h3>Mr. Krabs</h3>
            <p>Money! Money! Money!</p>
          </div>
        </div>
      </div>
    </div>

    <!-- КАЛЬКУЛЯТОР СПАНЧ БОБА (ЖЁЛТЫЙ, БЕЗ КРАСНОГО) -->
    <div v-if="selectedCharacter === 'spongebob'" class="calculator spongebob-theme">
      <div class="calc-card">
        <div class="header">
          <div class="header-emoji">🧽</div>
          <h1>SPONGEBOB <span>CALCULATOR</span></h1>
          <p class="tagline">"I'm ready! I'm ready!"</p>
        </div>
        <div class="display">
          <div class="expression" v-if="expression">{{ expression }} =</div>
          <div class="result">{{ currentValue || '0' }}</div>
        </div>
        <div class="keyboard">
          <div class="row">
            <button class="btn" @click="clear">C</button>
            <button class="btn" @click="toggleSign">±</button>
            <button class="btn" @click="percentage">%</button>
            <button class="btn operator" @click="setOperator('/')">÷</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('7')">7</button>
            <button class="btn number" @click="appendNumber('8')">8</button>
            <button class="btn number" @click="appendNumber('9')">9</button>
            <button class="btn operator" @click="setOperator('*')">×</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('4')">4</button>
            <button class="btn number" @click="appendNumber('5')">5</button>
            <button class="btn number" @click="appendNumber('6')">6</button>
            <button class="btn operator" @click="setOperator('-')">−</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('1')">1</button>
            <button class="btn number" @click="appendNumber('2')">2</button>
            <button class="btn number" @click="appendNumber('3')">3</button>
            <button class="btn operator" @click="setOperator('+')">+</button>
          </div>
          <div class="row">
            <button class="btn number zero" @click="appendNumber('0')">0</button>
            <button class="btn number" @click="appendDecimal">.</button>
            <button class="btn equals" @click="calculate">=</button>
          </div>
        </div>
        <div class="footer">
          <p>★ Bikini Bottom ★</p>
          <button class="change-btn" @click="backToSelect">← Change Character</button>
        </div>
      </div>
    </div>

    <!-- КАЛЬКУЛЯТОР ПАТРИКА (РОЗОВЫЙ) -->
    <div v-if="selectedCharacter === 'patrick'" class="calculator patrick-theme">
      <div class="calc-card">
        <div class="header">
          <div class="header-emoji">⭐</div>
          <h1>PATRICK <span>CALCULATOR</span></h1>
          <p class="tagline">"The inner machinations of my mind are an enigma"</p>
        </div>
        <div class="display">
          <div class="expression" v-if="expression">{{ expression }} =</div>
          <div class="result">{{ currentValue || '0' }}</div>
        </div>
        <div class="keyboard">
          <div class="row">
            <button class="btn" @click="clear">C</button>
            <button class="btn" @click="toggleSign">±</button>
            <button class="btn" @click="percentage">%</button>
            <button class="btn operator" @click="setOperator('/')">÷</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('7')">7</button>
            <button class="btn number" @click="appendNumber('8')">8</button>
            <button class="btn number" @click="appendNumber('9')">9</button>
            <button class="btn operator" @click="setOperator('*')">×</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('4')">4</button>
            <button class="btn number" @click="appendNumber('5')">5</button>
            <button class="btn number" @click="appendNumber('6')">6</button>
            <button class="btn operator" @click="setOperator('-')">−</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('1')">1</button>
            <button class="btn number" @click="appendNumber('2')">2</button>
            <button class="btn number" @click="appendNumber('3')">3</button>
            <button class="btn operator" @click="setOperator('+')">+</button>
          </div>
          <div class="row">
            <button class="btn number zero" @click="appendNumber('0')">0</button>
            <button class="btn number" @click="appendDecimal">.</button>
            <button class="btn equals" @click="calculate">=</button>
          </div>
        </div>
        <div class="footer">
          <p>★ Under a rock ★</p>
          <button class="change-btn" @click="backToSelect">← Change Character</button>
        </div>
      </div>
    </div>

    <!-- КАЛЬКУЛЯТОР СКВИДВАРДА (ТУСКЛЫЙ БИРЮЗОВЫЙ) -->
    <div v-if="selectedCharacter === 'squidward'" class="calculator squidward-theme">
      <div class="calc-card">
        <div class="header">
          <div class="header-emoji">🐙</div>
          <h1>SQUIDWARD <span>CALCULATOR</span></h1>
          <p class="tagline">"I hate all of you."</p>
        </div>
        <div class="display">
          <div class="expression" v-if="expression">{{ expression }} =</div>
          <div class="result">{{ currentValue || '0' }}</div>
        </div>
        <div class="keyboard">
          <div class="row">
            <button class="btn" @click="clear">C</button>
            <button class="btn" @click="toggleSign">±</button>
            <button class="btn" @click="percentage">%</button>
            <button class="btn operator" @click="setOperator('/')">÷</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('7')">7</button>
            <button class="btn number" @click="appendNumber('8')">8</button>
            <button class="btn number" @click="appendNumber('9')">9</button>
            <button class="btn operator" @click="setOperator('*')">×</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('4')">4</button>
            <button class="btn number" @click="appendNumber('5')">5</button>
            <button class="btn number" @click="appendNumber('6')">6</button>
            <button class="btn operator" @click="setOperator('-')">−</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('1')">1</button>
            <button class="btn number" @click="appendNumber('2')">2</button>
            <button class="btn number" @click="appendNumber('3')">3</button>
            <button class="btn operator" @click="setOperator('+')">+</button>
          </div>
          <div class="row">
            <button class="btn number zero" @click="appendNumber('0')">0</button>
            <button class="btn number" @click="appendDecimal">.</button>
            <button class="btn equals" @click="calculate">=</button>
          </div>
        </div>
        <div class="footer">
          <p>★ Easter Island head ★</p>
          <button class="change-btn" @click="backToSelect">← Change Character</button>
        </div>
      </div>
    </div>

    <!-- КАЛЬКУЛЯТОР МИСТЕРА КРАБСА (КРАСНЫЙ, НО ПРИГЛУШЁННЫЙ) -->
    <div v-if="selectedCharacter === 'mrkrabs'" class="calculator krabs-theme">
      <div class="calc-card">
        <div class="header">
          <div class="header-emoji">🦀</div>
          <h1>MR. KRABS <span>CALCULATOR</span></h1>
          <p class="tagline">"Money! Money! Money!"</p>
        </div>
        <div class="display">
          <div class="expression" v-if="expression">{{ expression }} =</div>
          <div class="result">{{ currentValue || '0' }}</div>
        </div>
        <div class="keyboard">
          <div class="row">
            <button class="btn" @click="clear">C</button>
            <button class="btn" @click="toggleSign">±</button>
            <button class="btn" @click="percentage">%</button>
            <button class="btn operator" @click="setOperator('/')">÷</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('7')">7</button>
            <button class="btn number" @click="appendNumber('8')">8</button>
            <button class="btn number" @click="appendNumber('9')">9</button>
            <button class="btn operator" @click="setOperator('*')">×</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('4')">4</button>
            <button class="btn number" @click="appendNumber('5')">5</button>
            <button class="btn number" @click="appendNumber('6')">6</button>
            <button class="btn operator" @click="setOperator('-')">−</button>
          </div>
          <div class="row">
            <button class="btn number" @click="appendNumber('1')">1</button>
            <button class="btn number" @click="appendNumber('2')">2</button>
            <button class="btn number" @click="appendNumber('3')">3</button>
            <button class="btn operator" @click="setOperator('+')">+</button>
          </div>
          <div class="row">
            <button class="btn number zero" @click="appendNumber('0')">0</button>
            <button class="btn number" @click="appendDecimal">.</button>
            <button class="btn equals" @click="calculate">=</button>
          </div>
        </div>
        <div class="footer">
          <p>★ Krusty Krab ★</p>
          <button class="change-btn" @click="backToSelect">← Change Character</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const selectedCharacter = ref(null)
const currentValue = ref('0')
const previousValue = ref(null)
const operator = ref(null)
const waitingForOperand = ref(false)
const expression = ref('')

const selectCharacter = (char) => {
  selectedCharacter.value = char
  clear()
}

const backToSelect = () => {
  selectedCharacter.value = null
  clear()
}

const appendNumber = (num) => {
  if (waitingForOperand.value) {
    currentValue.value = num
    waitingForOperand.value = false
  } else {
    currentValue.value = currentValue.value === '0' ? num : currentValue.value + num
  }
}

const appendDecimal = () => {
  if (!currentValue.value.includes('.')) {
    if (waitingForOperand.value) {
      currentValue.value = '0.'
      waitingForOperand.value = false
    } else {
      currentValue.value += '.'
    }
  }
}

const setOperator = (op) => {
  if (operator.value && !waitingForOperand.value) calculate()
  previousValue.value = parseFloat(currentValue.value)
  operator.value = op
  waitingForOperand.value = true
  const opSymbol = op === '*' ? '×' : op === '/' ? '÷' : op
  expression.value = `${previousValue.value} ${opSymbol}`
}

const calculate = () => {
  if (!operator.value || waitingForOperand.value) return
  const prev = previousValue.value
  const curr = parseFloat(currentValue.value)
  let result = 0
  switch (operator.value) {
    case '+': result = prev + curr; break
    case '-': result = prev - curr; break
    case '*': result = prev * curr; break
    case '/': result = prev / curr; break
    default: return
  }
  currentValue.value = String(Math.round(result * 1e8) / 1e8)
  operator.value = null
  previousValue.value = null
  waitingForOperand.value = false
  expression.value = ''
}

const clear = () => {
  currentValue.value = '0'
  previousValue.value = null
  operator.value = null
  waitingForOperand.value = false
  expression.value = ''
}

const toggleSign = () => {
  currentValue.value = String(parseFloat(currentValue.value) * -1)
}

const percentage = () => {
  currentValue.value = String(parseFloat(currentValue.value) / 100)
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  overflow: hidden;
}

.spongebob-app {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100vw;
  height: 100vh;
  background: #7ec8e0;
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Comic Neue', 'Comic Sans MS', 'Chalkboard SE', cursive;
  overflow: hidden;
}

/* Пузырьки */
.bubble {
  position: fixed;
  bottom: -50px;
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9), rgba(255,255,255,0.3));
  border-radius: 50%;
  pointer-events: none;
  z-index: 0;
  animation: bubbleUp linear infinite;
}

@keyframes bubbleUp {
  0% {
    transform: translateY(0) scale(0.5);
    opacity: 0;
  }
  10% {
    opacity: 0.6;
  }
  90% {
    opacity: 0.6;
  }
  100% {
    transform: translateY(-100vh) scale(1.1);
    opacity: 0;
  }
}

/* ЭКРАН ВЫБОРА */
.character-select {
  position: relative;
  z-index: 2;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.select-card {
  background: #fff8e7;
  border-radius: 80px;
  padding: 40px 50px;
  max-width: 1100px;
  width: auto;
  min-width: 600px;
  text-align: center;
  border: 8px solid #f0b000;
  box-shadow: 0 30px 50px rgba(0, 0, 0, 0.3);
}

.pineapple {
  font-size: 72px;
  margin-bottom: 20px;
  animation: bounce 1s ease infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-15px);
  }
}

.select-card h1 {
  font-size: 48px;
  color: #c96f0e;
  margin-bottom: 15px;
}

.sub {
  font-size: 20px;
  color: #a0581a;
  margin-bottom: 40px;
  font-weight: bold;
}

.characters-grid {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 25px;
}

.character {
  background: #fff2cc;
  border-radius: 50px;
  padding: 30px 25px;
  cursor: pointer;
  transition: all 0.3s;
  border: 3px solid #f0b000;
  text-align: center;
  min-width: 180px;
}

.character:hover {
  transform: scale(1.05);
  background: #ffe680;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
}

.char-emoji {
  font-size: 64px;
  margin-bottom: 15px;
}

.character h3 {
  font-size: 26px;
  color: #c96f0e;
  margin-bottom: 8px;
}

.character p {
  font-size: 14px;
  color: #a0581a;
  font-weight: bold;
}

/* КАЛЬКУЛЯТОРЫ */
.calculator {
  position: relative;
  z-index: 2;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.calc-card {
  max-width: 550px;
  width: 100%;
  border-radius: 50px;
  padding: 30px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.header {
  text-align: center;
  margin-bottom: 25px;
}

.header-emoji {
  font-size: 48px;
  margin-bottom: 10px;
}

.header h1 {
  font-size: 28px;
  letter-spacing: 2px;
  font-weight: 900;
  color: #1a1a1a;
}

.header h1 span {
  font-size: 16px;
  font-weight: 700;
  color: #1a1a1a;
}

.tagline {
  font-size: 12px;
  margin-top: 8px;
  font-style: italic;
  font-weight: bold;
  color: #1a1a1a;
  background: rgba(255, 255, 200, 0.5);
  display: inline-block;
  padding: 4px 12px;
  border-radius: 30px;
}

.display {
  border-radius: 30px;
  padding: 20px 25px;
  margin-bottom: 25px;
  text-align: right;
}

.expression {
  font-size: 16px;
  min-height: 24px;
  font-weight: bold;
}

.result {
  font-size: 48px;
  font-weight: bold;
  font-family: monospace;
}

.keyboard {
  margin-bottom: 25px;
}

.row {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.btn {
  flex: 1;
  padding: 14px 0;
  font-size: 20px;
  font-weight: bold;
  border: none;
  border-radius: 40px;
  transition: all 0.2s;
  cursor: pointer;
  font-family: inherit;
  background: rgba(255, 255, 255, 0.85);
  color: #1a1a2e;
}

.btn:hover {
  transform: scale(1.02);
  filter: brightness(0.95);
}

.number {
  font-size: 26px;
}

.operator {
  font-size: 26px;
}

.equals {
  background: #5a9e4e;
  color: #fff;
  font-size: 26px;
}

.zero {
  flex: 1;
}

.footer {
  text-align: center;
  padding-top: 15px;
  border-top: 2px dashed rgba(0, 0, 0, 0.15);
}

.footer p {
  font-size: 12px;
  margin-bottom: 12px;
  font-weight: bold;
  opacity: 1;
  display: inline-block;
  padding: 4px 12px;
  border-radius: 30px;
}

.change-btn {
  background: rgba(255, 255, 255, 0.7);
  border: 2px solid #c96f0e;
  padding: 6px 16px;
  border-radius: 30px;
  cursor: pointer;
  font-family: inherit;
  font-size: 12px;
  font-weight: bold;
  transition: all 0.2s;
  color: #c96f0e;
}

.change-btn:hover {
  transform: scale(1.05);
  background: #ffe680;
}

/* ========== ТЕМЫ ПЕРСОНАЖЕЙ ========== */

/* СПАНЧ БОБ */
.spongebob-theme .calc-card {
  background: #ffe44d;
}
.spongebob-theme .display {
  background: rgba(0, 0, 0, 0.15);
}
.spongebob-theme .expression,
.spongebob-theme .result {
  color: #1a1a1a;
}
.spongebob-theme .operator {
  background: #f0b000;
  color: #1a1a1a;
}
.spongebob-theme .footer p {
  color: #1a1a1a;
  background: rgba(0, 0, 0, 0.1);
}

/* ПАТРИК */
.patrick-theme .calc-card {
  background: #ffb3ba;
}
.patrick-theme .display {
  background: rgba(0, 0, 0, 0.1);
}
.patrick-theme .expression,
.patrick-theme .result {
  color: #4a2a3a;
}
.patrick-theme .operator {
  background: #f097aa;
  color: #4a2a3a;
}
.patrick-theme .footer p {
  color: #4a2a3a;
  background: rgba(255, 255, 200, 0.3);
}

/* СКВИДВАРД */
.squidward-theme .calc-card {
  background: #8cb3a8;
}
.squidward-theme .display {
  background: rgba(0, 0, 0, 0.15);
}
.squidward-theme .expression,
.squidward-theme .result {
  color: #1e2e26;
}
.squidward-theme .operator {
  background: #6b8e7b;
  color: #1e2e26;
}
.squidward-theme .footer p {
  color: #1e2e26;
  background: rgba(255, 255, 200, 0.3);
}

/* МИСТЕР КРАБС */
.krabs-theme .calc-card {
  background: #d95b3a;
}
.krabs-theme .display {
  background: rgba(0, 0, 0, 0.3);
}
.krabs-theme .expression,
.krabs-theme .result {
  color: #fff2cc;
}
.krabs-theme .header h1,
.krabs-theme .header h1 span,
.krabs-theme .tagline {
  color: #fff2cc !important;
  background: rgba(0, 0, 0, 0.2) !important;
}
.krabs-theme .operator {
  background: #f0b000;
  color: #2c2c2c;
}
.krabs-theme .btn {
  background: #fff2cc;
  color: #2c2c2c;
}
.krabs-theme .footer p {
  color: #fff2cc;
  background: rgba(0, 0, 0, 0.2);
}

/* Адаптация под мобильные устройства */
@media (max-width: 700px) {
  .characters-grid {
    flex-direction: column;
    align-items: center;
  }
  .select-card {
    padding: 20px;
    min-width: auto;
    width: 95%;
  }
  .select-card h1 {
    font-size: 28px;
  }
  .character {
    padding: 15px;
    min-width: auto;
  }
  .calc-card {
    width: 95%;
    padding: 20px;
  }
  .result {
    font-size: 36px;
  }
  .btn {
    font-size: 16px;
    padding: 10px 0;
  }
  .number {
    font-size: 20px;
  }
  .header h1 {
    font-size: 22px;
  }
}
</style>