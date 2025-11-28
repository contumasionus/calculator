<template>
  <div class="calculator">
    <h2>Калькулятор подсетей</h2>

    <!-- Поле ввода IP -->
    <div class="input-group">
      <label for="ipInput">IP-адрес:</label>
      <input
        id="ipInput"
        v-model="ipInput"
        placeholder="192.168.1.150"
        @keyup.enter="calculate"
      />
      <span v-if="!isValid && ipInput" class="error">Неверный IP</span>
    </div>

    <!-- Выбор маски -->
    <div class="input-group">
      <label for="maskSelect">Маска подсети:</label>
      <select id="maskSelect" v-model="selectedMask" @change="calculate">
        <option v-for="mask in masks" :key="mask" :value="mask">
          {{ mask }}
        </option>
      </select>
    </div>

    <!-- Кнопка рассчитать -->
    <button
      :disabled="!isValid || !selectedMask"
      @click="calculate"
      class="calculate-btn"
    >
      Рассчитать
    </button>

    <!-- Результаты -->
    <div v-if="showResults" class="results">
      <p><strong>Текущий IP:</strong> {{ ipInput }}</p>
      <p><strong>Выбранная маска:</strong> {{ selectedMask }}</p>
      <p><strong>Адрес сети:</strong> {{ networkAddress }}</p>
      <p><strong>Количество адресов:</strong> {{ addressCount }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// === Константы: список всех допустимых масок ===
const masks = [
  '255.255.255.0',
  '255.255.255.128',
  '255.255.255.192',
  '255.255.255.224',
  '255.255.255.240',
  '255.255.255.248',
  '255.255.255.252',
  '255.255.255.254',
  '255.255.255.255',
  '255.255.254.0',
  '255.255.252.0',
  '255.255.248.0',
  '255.255.240.0',
  '255.255.224.0',
  '255.255.192.0',
  '255.255.128.0',
  '255.255.0.0',
  '255.254.0.0',
  '255.252.0.0',
  '255.248.0.0',
  '255.240.0.0',
  '255.224.0.0',
  '255.192.0.0',
  '255.128.0.0',
  '255.0.0.0',
  '254.0.0.0',
  '252.0.0.0',
  '248.0.0.0',
  '240.0.0.0',
  '224.0.0.0',
  '192.0.0.0',
  '128.0.0.0',
  '0.0.0.0'
]

// === Реактивные данные ===
const ipInput = ref('192.168.1.150')
const selectedMask = ref('255.255.255.0')
const showResults = ref(false)

// === Валидация IP ===
function isIpValid(ip) {
  const ipRegex = /^(\d{1,3})\.(\d{1,3})\.(\d{1,3})\.(\d{1,3})$/
  if (!ipRegex.test(ip)) return false
  return ip.split('.').every(part => {
    const num = Number(part)
    return num >= 0 && num <= 255
  })
}

// === Расчёт адреса сети ===
function getNetworkAddress(ip, mask) {
  const ipOctets = ip.split('.').map(Number)
  const maskOctets = mask.split('.').map(Number)
  const netOctets = ipOctets.map((oct, i) => oct & maskOctets[i])
  return netOctets.join('.')
}

// === Расчёт количества доступных адресов ===
function getAddressesCount(mask) {
  let binaryMask = ''
  for (const octet of mask.split('.')) {
    binaryMask += Number(octet).toString(2).padStart(8, '0')
  }
  const oneCount = binaryMask.replace(/0/g, '').length
  const hostBits = 32 - oneCount
  if (hostBits === 0) return 1
  if (hostBits === 1) return 2
  return Math.pow(2, hostBits) - 2
}

// === Вычисляемые свойства ===
const isValid = computed(() => isIpValid(ipInput.value))
const networkAddress = computed(() => {
  if (!isValid.value || !selectedMask.value) return ''
  return getNetworkAddress(ipInput.value, selectedMask.value)
})
const addressCount = computed(() => {
  if (!isValid.value || !selectedMask.value) return ''
  return getAddressesCount(selectedMask.value)
})

// === Метод расчёта ===
function calculate() {
  if (isValid.value && selectedMask.value) {
    showResults.value = true
  } else {
    showResults.value = false
  }
}
</script>

<style scoped>
.calculator {
  max-width: 500px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: #f9f9f9;
  font-family: Arial, sans-serif;
}

.input-group {
  margin: 15px 0;
}

.input-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.input-group input,
.input-group select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.error {
  color: red;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

.calculate-btn {
  width: 100%;
  padding: 10px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 15px;
}

.calculate-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.results {
  margin-top: 20px;
  padding: 15px;
  background: #e9f7ef;
  border: 1px solid #c3e6cb;
  border-radius: 4px;
}

.results p {
  margin: 5px 0;
  font-size: 14px;
}
</style>