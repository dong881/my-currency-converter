<template>
  <div class="currency-converter">
    <h1>💱 貨幣轉換器</h1>
    <p class="subtitle">即時匯率查詢與貨幣轉換</p>
    <div class="converter-container">
      <div class="input-group">
        <label for="amount">金額</label>
        <input
          id="amount"
          name="amount"
          v-model.number="amount"
          type="number"
          placeholder="輸入金額"
          min="0"
          max="999999999999"
          step="0.01"
          autocomplete="off"
          aria-label="輸入轉換金額"
          @keyup.enter="convertCurrency"
        />
      </div>

      <div class="currency-select-group">
        <div class="select-wrapper">
          <label for="fromCurrency">來源貨幣</label>
          <select id="fromCurrency" name="fromCurrency" v-model="fromCurrency" aria-label="選擇來源貨幣">
            <option v-for="currency in currencies" :key="currency.code" :value="currency.code">
              {{ currency.flag }} {{ currency.code }} - {{ currency.name }}
            </option>
          </select>
        </div>

        <button
          class="swap-button"
          @click="swapCurrencies"
          title="交換貨幣"
          aria-label="交換來源與目標貨幣"
        >
          ⇄
        </button>

        <div class="select-wrapper">
          <label for="toCurrency">目標貨幣</label>
          <select id="toCurrency" name="toCurrency" v-model="toCurrency" aria-label="選擇目標貨幣">
            <option v-for="currency in currencies" :key="currency.code" :value="currency.code">
              {{ currency.flag }} {{ currency.code }} - {{ currency.name }}
            </option>
          </select>
        </div>
      </div>

      <button
        class="convert-button"
        @click="convertCurrency"
        :disabled="loading"
        aria-label="執行貨幣轉換"
      >
        <span v-if="loading" class="loading-text">轉換中<span class="loading-dots"></span></span>
        <span v-else>轉換</span>
      </button>

      <div v-if="error" class="error-message" role="alert">
        <span>{{ error }}</span>
        <button class="error-dismiss" @click="dismissError" aria-label="關閉錯誤訊息">✕</button>
      </div>

      <transition name="fade">
        <div v-if="result !== null && !loading" class="result" role="status" aria-live="polite">
          <h2>轉換結果</h2>
          <p class="result-amount">
            {{ formatNumber(amount) }} {{ fromCurrency }} =
            <strong>{{ formatNumber(result) }} {{ toCurrency }}</strong>
          </p>
          <p class="exchange-rate">
            匯率: 1 {{ fromCurrency }} = {{ formatRate(exchangeRate) }} {{ toCurrency }}
          </p>
          <p v-if="lastUpdate" class="last-update">
            最後更新: {{ lastUpdate }}
          </p>
        </div>
      </transition>

      <div v-if="result === null && !loading && !error" class="empty-state" role="status">
        <p>選擇貨幣並輸入金額，點擊轉換查看匯率</p>
      </div>
    </div>
    <footer class="app-footer">
      <p>匯率資料來源: ExchangeRate-API</p>
    </footer>
  </div>
</template>

<script>
const CACHE_DURATION = 5 * 60 * 1000 // 5 minutes
const FETCH_TIMEOUT = 10000 // 10 seconds
const MAX_AMOUNT = 999999999999
const numberFormatter = new Intl.NumberFormat('en-US', {
  minimumFractionDigits: 2,
  maximumFractionDigits: 2
})

export default {
  name: 'CurrencyConverter',
  data() {
    return {
      amount: 1,
      fromCurrency: 'USD',
      toCurrency: 'TWD',
      result: null,
      exchangeRate: 0,
      loading: false,
      error: null,
      lastUpdate: null,
      rateCache: {},
      currencies: [
        { code: 'AUD', name: '澳幣', flag: '🇦🇺' },
        { code: 'BRL', name: '巴西雷亞爾', flag: '🇧🇷' },
        { code: 'CAD', name: '加幣', flag: '🇨🇦' },
        { code: 'CHF', name: '瑞士法郎', flag: '🇨🇭' },
        { code: 'CNY', name: '人民幣', flag: '🇨🇳' },
        { code: 'DKK', name: '丹麥克朗', flag: '🇩🇰' },
        { code: 'EUR', name: '歐元', flag: '🇪🇺' },
        { code: 'GBP', name: '英鎊', flag: '🇬🇧' },
        { code: 'HKD', name: '港幣', flag: '🇭🇰' },
        { code: 'IDR', name: '印尼盾', flag: '🇮🇩' },
        { code: 'INR', name: '印度盧比', flag: '🇮🇳' },
        { code: 'JPY', name: '日圓', flag: '🇯🇵' },
        { code: 'KRW', name: '韓元', flag: '🇰🇷' },
        { code: 'MXN', name: '墨西哥披索', flag: '🇲🇽' },
        { code: 'MYR', name: '馬來西亞幣', flag: '🇲🇾' },
        { code: 'NOK', name: '挪威克朗', flag: '🇳🇴' },
        { code: 'NZD', name: '紐西蘭幣', flag: '🇳🇿' },
        { code: 'PHP', name: '菲律賓披索', flag: '🇵🇭' },
        { code: 'PLN', name: '波蘭茲羅提', flag: '🇵🇱' },
        { code: 'RUB', name: '俄羅斯盧布', flag: '🇷🇺' },
        { code: 'SEK', name: '瑞典克朗', flag: '🇸🇪' },
        { code: 'SGD', name: '新加坡幣', flag: '🇸🇬' },
        { code: 'THB', name: '泰銖', flag: '🇹🇭' },
        { code: 'TRY', name: '土耳其里拉', flag: '🇹🇷' },
        { code: 'TWD', name: '新台幣', flag: '🇹🇼' },
        { code: 'USD', name: '美元', flag: '🇺🇸' },
        { code: 'VND', name: '越南盾', flag: '🇻🇳' },
        { code: 'ZAR', name: '南非蘭特', flag: '🇿🇦' },
      ]
    }
  },
  methods: {
    formatNumber(num) {
      if (num === null || num === undefined || isNaN(num)) return '0.00'
      return numberFormatter.format(num)
    },
    formatRate(rate) {
      if (!rate || isNaN(rate)) return '0.000000'
      return rate.toFixed(6)
    },
    dismissError() {
      this.error = null
    },
    getCachedRates(currency) {
      const cached = this.rateCache[currency]
      if (cached && (Date.now() - cached.timestamp) < CACHE_DURATION) {
        return cached.data
      }
      return null
    },
    setCachedRates(currency, data) {
      this.rateCache[currency] = { data, timestamp: Date.now() }
    },
    validateAmount() {
      if (this.amount === null || this.amount === undefined || this.amount === '') {
        this.error = '請輸入金額'
        return false
      }
      if (isNaN(this.amount)) {
        this.error = '請輸入有效的數字'
        return false
      }
      if (this.amount <= 0) {
        this.error = '請輸入大於零的金額'
        return false
      }
      if (this.amount > MAX_AMOUNT) {
        this.error = '金額超出允許範圍'
        return false
      }
      return true
    },
    async fetchWithTimeout(url, timeout) {
      const controller = new AbortController()
      const timeoutId = setTimeout(() => controller.abort(), timeout)
      try {
        const response = await fetch(url, { signal: controller.signal })
        return response
      } finally {
        clearTimeout(timeoutId)
      }
    },
    async convertCurrency() {
      if (!this.validateAmount()) {
        return
      }

      if (this.fromCurrency === this.toCurrency) {
        this.exchangeRate = 1
        this.result = this.amount
        this.lastUpdate = new Date().toLocaleString('zh-TW')
        return
      }

      this.loading = true
      this.error = null
      this.result = null

      try {
        const cachedData = this.getCachedRates(this.fromCurrency)
        let data

        if (cachedData) {
          data = cachedData
        } else {
          const response = await this.fetchWithTimeout(
            `https://api.exchangerate-api.com/v4/latest/${this.fromCurrency}`,
            FETCH_TIMEOUT
          )

          if (!response.ok) {
            throw new Error('無法獲取匯率資料，請稍後再試')
          }

          data = await response.json()
          this.setCachedRates(this.fromCurrency, data)
        }

        if (data.rates && data.rates[this.toCurrency]) {
          this.exchangeRate = data.rates[this.toCurrency]
          this.result = this.amount * this.exchangeRate
          if (data.time_last_updated) {
            this.lastUpdate = new Date(data.time_last_updated * 1000).toLocaleString('zh-TW')
          }
        } else {
          throw new Error('無法找到指定的貨幣匯率')
        }
      } catch (err) {
        if (err.name === 'AbortError') {
          this.error = '請求逾時，請檢查網路連線後再試'
        } else {
          this.error = err.message || '轉換失敗，請稍後再試'
        }
      } finally {
        this.loading = false
      }
    },
    swapCurrencies() {
      const temp = this.fromCurrency
      this.fromCurrency = this.toCurrency
      this.toCurrency = temp

      if (this.result !== null) {
        this.convertCurrency()
      }
    }
  },
  mounted() {
    this.convertCurrency()
  }
}
</script>

<style scoped>
.currency-converter {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

h1 {
  color: var(--color-text-light, #ffffff);
  text-align: center;
  margin-bottom: 8px;
  font-size: clamp(1.5rem, 4vw, 2rem);
}

.subtitle {
  color: rgba(255, 255, 255, 0.85);
  text-align: center;
  margin-bottom: 30px;
  font-size: 1rem;
}

.converter-container {
  background: var(--color-bg-card, #ffffff);
  border-radius: var(--radius-card, 12px);
  padding: 30px;
  box-shadow: var(--shadow-card, 0 4px 15px rgba(0, 0, 0, 0.15));
}

.input-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  color: var(--color-text-dark, #2c3e50);
  font-weight: 600;
  font-size: 0.95rem;
}

input[type="number"] {
  width: 100%;
  padding: 12px;
  font-size: 16px;
  border: 2px solid var(--color-border, #e0e0e0);
  border-radius: var(--radius-input, 8px);
  transition: border-color 0.3s, box-shadow 0.3s;
  -moz-appearance: textfield;
}

input[type="number"]:focus {
  outline: none;
  border-color: var(--color-primary, #42b983);
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2);
}

input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

.currency-select-group {
  display: flex;
  align-items: flex-end;
  gap: 10px;
  margin-bottom: 20px;
}

.select-wrapper {
  flex: 1;
  min-width: 0;
}

select {
  width: 100%;
  padding: 12px;
  font-size: 14px;
  border: 2px solid var(--color-border, #e0e0e0);
  border-radius: var(--radius-input, 8px);
  background: white;
  cursor: pointer;
  transition: border-color 0.3s, box-shadow 0.3s;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23666' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right 10px center;
  background-size: 16px;
  padding-right: 32px;
}

select:focus {
  outline: none;
  border-color: var(--color-primary, #42b983);
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2);
}

.swap-button {
  padding: 12px 16px;
  font-size: 20px;
  background: #f0f0f0;
  border: 2px solid var(--color-border, #e0e0e0);
  border-radius: var(--radius-input, 8px);
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 0;
  flex-shrink: 0;
}

.swap-button:hover {
  background: var(--color-primary, #42b983);
  color: white;
  border-color: var(--color-primary, #42b983);
  transform: rotate(180deg);
}

.swap-button:focus {
  outline: none;
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.2);
}

.swap-button:active {
  transform: rotate(180deg) scale(0.95);
}

.convert-button {
  width: 100%;
  padding: 15px;
  font-size: 18px;
  font-weight: 600;
  color: white;
  background: var(--color-primary, #42b983);
  border: none;
  border-radius: var(--radius-input, 8px);
  cursor: pointer;
  transition: background 0.3s, box-shadow 0.3s, transform 0.1s;
}

.convert-button:hover:not(:disabled) {
  background: var(--color-primary-dark, #35a372);
  box-shadow: 0 2px 8px rgba(66, 185, 131, 0.4);
}

.convert-button:focus {
  outline: none;
  box-shadow: 0 0 0 3px rgba(66, 185, 131, 0.3);
}

.convert-button:active:not(:disabled) {
  transform: scale(0.99);
}

.convert-button:disabled {
  background: var(--color-disabled, #cccccc);
  cursor: not-allowed;
}

.loading-text {
  display: inline-flex;
  align-items: center;
}

.loading-dots::after {
  content: '';
  animation: dots 1.5s steps(4, end) infinite;
  display: inline-block;
  width: 1.5em;
  text-align: left;
}

@keyframes dots {
  0% { content: ''; }
  25% { content: '.'; }
  50% { content: '..'; }
  75% { content: '...'; }
}

@media (prefers-reduced-motion: reduce) {
  .loading-dots::after {
    animation: none;
    content: '...';
  }

  .fade-enter-active,
  .fade-leave-active {
    transition: none;
  }

  .swap-button:hover {
    transform: none;
  }
}

.error-message {
  margin-top: 20px;
  padding: 15px;
  background: var(--color-error-bg, #ffeeee);
  color: var(--color-error-text, #cc3333);
  border: 1px solid var(--color-error-border, #ffcccc);
  border-radius: var(--radius-input, 8px);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.error-dismiss {
  background: none;
  border: none;
  color: var(--color-error-text, #cc3333);
  cursor: pointer;
  font-size: 16px;
  padding: 4px 8px;
  border-radius: 4px;
  flex-shrink: 0;
  transition: background 0.2s;
}

.error-dismiss:hover {
  background: rgba(204, 51, 51, 0.1);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

.result {
  margin-top: 30px;
  padding: 20px;
  background: var(--color-bg-result, #f8f9fa);
  border: 1px solid var(--color-border, #e0e0e0);
  border-radius: var(--radius-input, 8px);
  text-align: center;
  transition: box-shadow 0.3s;
}

.result:hover {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.result h2 {
  color: var(--color-text-dark, #2c3e50);
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 1.2rem;
}

.result-amount {
  font-size: 1.3rem;
  color: var(--color-text-dark, #2c3e50);
  margin: 15px 0;
  word-break: break-all;
}

.result-amount strong {
  color: var(--color-primary, #42b983);
  font-size: 1.5rem;
}

.exchange-rate {
  color: var(--color-text-muted, #666666);
  margin: 10px 0;
  font-size: 0.95rem;
}

.last-update {
  color: var(--color-text-subtle, #999999);
  font-size: 0.85rem;
  margin: 10px 0 0 0;
}

.empty-state {
  margin-top: 20px;
  padding: 20px;
  text-align: center;
  color: var(--color-text-subtle, #999999);
  font-size: 0.95rem;
}

.app-footer {
  text-align: center;
  margin-top: 20px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.85rem;
}

@media (max-width: 480px) {
  .currency-select-group {
    flex-direction: column;
    align-items: stretch;
  }

  .swap-button {
    align-self: center;
    transform: rotate(90deg);
  }

  .swap-button:hover {
    transform: rotate(270deg);
  }

  .converter-container {
    padding: 20px;
  }

  .result-amount {
    font-size: 1.1rem;
  }

  .result-amount strong {
    font-size: 1.3rem;
  }
}
</style>
