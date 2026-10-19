<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budget') }}</h3>
      </div>
      <div class="budget-control">
        <div class="budget-display">{{ formatCurrency(budget) }}</div>
        <input
          type="range"
          class="budget-slider"
          min="0"
          max="500000"
          step="1000"
          v-model.number="budget"
        />
        <div class="budget-hint">{{ t('restocking.budgetLabel') }}</div>
      </div>
    </div>

    <div class="stats-grid">
      <div class="stat-card info">
        <div class="stat-label">{{ t('restocking.totalItems') }}</div>
        <div class="stat-value">{{ recommendations.length }}</div>
      </div>
      <div class="stat-card success">
        <div class="stat-label">{{ t('restocking.totalUnits') }}</div>
        <div class="stat-value">{{ totalUnits.toLocaleString() }}</div>
      </div>
      <div class="stat-card warning">
        <div class="stat-label">{{ t('restocking.totalCost') }}</div>
        <div class="stat-value">{{ formatCurrency(totalCost) }}</div>
      </div>
    </div>

    <div v-if="orderSuccess" class="success-banner">
      {{ t('restocking.orderPlaced') }}
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.recommended') }}</h3>
        <button
          class="place-order-btn"
          :disabled="recommendations.length === 0 || orderSubmitting"
          @click="placeOrder"
        >
          {{ t('restocking.placeOrder') }}
        </button>
      </div>

      <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else-if="recommendations.length === 0 && budget === 0" class="empty-state">
        {{ t('restocking.zeroBudget') }}
      </div>
      <div v-else-if="recommendations.length === 0" class="empty-state">
        {{ t('restocking.noItems') }}
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>{{ t('restocking.table.itemName') }}</th>
              <th>{{ t('restocking.table.sku') }}</th>
              <th>{{ t('restocking.table.trend') }}</th>
              <th class="col-num">{{ t('restocking.table.unitsToOrder') }}</th>
              <th class="col-num">{{ t('restocking.table.unitCost') }}</th>
              <th class="col-num">{{ t('restocking.table.totalCost') }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in recommendations" :key="item.sku">
              <td>{{ item.item_name }}</td>
              <td><code>{{ item.sku }}</code></td>
              <td>
                <span :class="['badge', item.trend]">{{ item.trend }}</span>
              </td>
              <td class="col-num">{{ item.quantity.toLocaleString() }}</td>
              <td class="col-num">{{ formatCurrency(item.unit_cost) }}</td>
              <td class="col-num"><strong>{{ formatCurrency(item.item_total) }}</strong></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useFilters } from '../composables/useFilters'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()
    const { selectedLocation, selectedCategory, getCurrentFilters } = useFilters()

    const loading = ref(true)
    const error = ref(null)
    const budget = ref(50000)
    const forecasts = ref([])
    const inventoryMap = ref(new Map())
    const orderSubmitting = ref(false)
    const orderSuccess = ref(false)

    const formatCurrency = (value) => {
      const symbol = currentCurrency.value === 'JPY' ? '¥' : '$'
      if (currentCurrency.value === 'JPY') {
        return `${symbol}${Math.round(value).toLocaleString()}`
      }
      return `${symbol}${value.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`
    }

    const recommendations = computed(() => {
      const candidates = []
      for (const forecast of forecasts.value) {
        const inv = inventoryMap.value.get(forecast.item_sku)
        if (!inv) continue
        const quantity_to_order = Math.max(0, forecast.forecasted_demand - inv.quantity_on_hand)
        if (quantity_to_order === 0) continue
        candidates.push({
          sku: forecast.item_sku,
          item_name: forecast.item_name,
          trend: forecast.trend,
          unit_cost: inv.unit_cost,
          quantity_to_order
        })
      }

      candidates.sort((a, b) => a.unit_cost - b.unit_cost)

      const result = []
      let remaining = budget.value
      for (const c of candidates) {
        if (remaining <= 0) break
        const full_cost = c.quantity_to_order * c.unit_cost
        if (full_cost <= remaining) {
          result.push({ ...c, quantity: c.quantity_to_order, item_total: full_cost })
          remaining -= full_cost
        } else {
          const qty = Math.floor(remaining / c.unit_cost)
          if (qty > 0) {
            result.push({ ...c, quantity: qty, item_total: qty * c.unit_cost })
            remaining = 0
          }
        }
      }
      return result
    })

    const totalUnits = computed(() => recommendations.value.reduce((sum, r) => sum + r.quantity, 0))
    const totalCost = computed(() => recommendations.value.reduce((sum, r) => sum + r.item_total, 0))

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        const filters = getCurrentFilters()
        const [demandData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory(filters)
        ])
        forecasts.value = demandData
        const map = new Map()
        for (const item of inventoryData) {
          if (!map.has(item.sku)) map.set(item.sku, item)
        }
        inventoryMap.value = map
      } catch (err) {
        error.value = 'Failed to load data: ' + err.message
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (recommendations.value.length === 0) return
      try {
        orderSubmitting.value = true
        await api.createRestockingOrder({
          items: recommendations.value.map(r => ({
            sku: r.sku,
            item_name: r.item_name,
            quantity: r.quantity,
            unit_cost: r.unit_cost,
            item_total: r.item_total
          })),
          total_cost: totalCost.value
        })
        orderSuccess.value = true
        setTimeout(() => { orderSuccess.value = false }, 4000)
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
      } finally {
        orderSubmitting.value = false
      }
    }

    watch(budget, () => { orderSuccess.value = false })
    watch([selectedLocation, selectedCategory], loadData)
    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      recommendations,
      totalUnits,
      totalCost,
      orderSubmitting,
      orderSuccess,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-card .card-header {
  margin-bottom: 0;
}

.budget-control {
  padding: 1.25rem 0 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.budget-display {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  cursor: pointer;
  height: 6px;
}

.budget-hint {
  font-size: 0.813rem;
  color: #64748b;
}

.success-banner {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #a7f3d0;
  border-radius: 8px;
  padding: 1rem 1.25rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}

.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.5rem 1.25rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}

.col-num {
  text-align: right;
}

code {
  font-family: monospace;
  font-size: 0.813rem;
  color: #475569;
}
</style>
