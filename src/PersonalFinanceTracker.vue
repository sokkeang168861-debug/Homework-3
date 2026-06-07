<template>
  <div class="container">
    <h1 class="text-2xl">Personal Finance Tracker</h1>

    <!-- Add Transaction -->
    <div class="form">
      <input
        v-model="description"
        type="text"
        placeholder="Description"
      />

      <input
        v-model.number="amount"
        type="number"
        placeholder="Amount"
      />

      <select v-model="type">
        <option value="income">Income</option>
        <option value="expense">Expense</option>
      </select>

      <button class="add-btn" @click="addNewTransaction">
        Add
      </button>

      <button class="clear-btn" @click="clearAll">
        Clear All
      </button>
    </div>

    <!-- Filter -->
    <div class="filter">
      <label>Filter:</label>

      <select v-model="filterType">
        <option value="all">All</option>
        <option value="income">Income</option>
        <option value="expense">Expense</option>
      </select>
    </div>

    <!-- Summary -->
    <div class="summary">
      <div class="card">
        <h3>Income</h3>
        <p>${{ totalIncome }}</p>
      </div>

      <div class="card">
        <h3>Expenses</h3>
        <p>${{ totalExpenses }}</p>
      </div>

      <div class="card">
        <h3>Balance</h3>
        <p>${{ balance }}</p>
      </div>

      <div class="card">
        <h3>Status</h3>
        <p>{{ budgetStatus }}</p>
      </div>
    </div>

    <!-- Budget Progress -->
    <div class="budget-section">
      <h3>Budget Limit: ${{ budgetLimit }}</h3>

      <div class="progress">
        <div
          class="progress-fill"
          :style="{ width: expensePercentage + '%' }"
        ></div>
      </div>

      <p>{{ expensePercentage.toFixed(0) }}% Used</p>
    </div>

    <!-- Transactions -->
    <div class="section">
      <h2>Transactions</h2>

      <div
        v-for="item in filteredTransactions"
        :key="item.id"
        class="transaction"
        :class="item.type"
      >
        <div>
          <strong>{{ item.desc }}</strong>
          <br />
          {{ item.type }}
        </div>

        <div>
          ${{ item.amount }}

          <button
            class="delete-btn"
            @click="deleteTransaction(item.id)"
          >
            Delete
          </button>
        </div>
      </div>

      <p v-if="filteredTransactions.length === 0">
        No Transactions Found
      </p>
    </div>

    <!-- Category Summary -->
    <div class="section">
      <h2>Category Summary</h2>

      <div
        v-for="(value, key) in categorySummary"
        :key="key"
        class="summary-item"
      >
        <span>{{ key }}</span>
        <strong>${{ value }}</strong>
      </div>
    </div>

    <!-- Notification Log -->
    <div class="section">
      <h2>Notification Log</h2>

      <ul>
        <li
          v-for="(log, index) in notificationLog"
          :key="index"
        >
          {{ log }}
        </li>
      </ul>

      <p v-if="notificationLog.length === 0">
        No Notifications
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue"

/* Reactive State */
const transactions = ref([])
const filterType = ref("all")
const budgetLimit = ref(1000)
const notificationLog = ref([])

/* Form Inputs */
const description = ref("")
const amount = ref(null)
const type = ref("income")

/* Load Local Storage */
onMounted(() => {
  const savedTransactions = localStorage.getItem("transactions")

  if (savedTransactions) {
    transactions.value = JSON.parse(savedTransactions)
  }
})

/* Computed Properties */
const filteredTransactions = computed(() => {
  if (filterType.value === "all") {
    return transactions.value
  }

  return transactions.value.filter(
    item => item.type === filterType.value
  )
})

const totalIncome = computed(() => {
  return transactions.value
    .filter(item => item.type === "income")
    .reduce((sum, item) => sum + item.amount, 0)
})

const totalExpenses = computed(() => {
  return transactions.value
    .filter(item => item.type === "expense")
    .reduce((sum, item) => sum + item.amount, 0)
})

const balance = computed(() => {
  return totalIncome.value - totalExpenses.value
})

const isOverBudget = computed(() => {
  return totalExpenses.value > budgetLimit.value
})

const expensePercentage = computed(() => {
  return Math.min(
    (totalExpenses.value / budgetLimit.value) * 100,
    100
  )
})

const categorySummary = computed(() => {
  return transactions.value.reduce((summary, item) => {
    summary[item.type] =
      (summary[item.type] || 0) + item.amount

    return summary
  }, {})
})

const budgetStatus = computed(() => {
  return isOverBudget.value
    ? "Over Budget"
    : "Within Budget"
})

/* Methods */
function addTransaction(desc, amount, type) {
  transactions.value.push({
    id: Date.now(),
    desc,
    amount,
    type,
    date: new Date(),
  })
}

function addNewTransaction() {
  if (!description.value || !amount.value) {
    return
  }

  addTransaction(
    description.value,
    amount.value,
    type.value
  )

  description.value = ""
  amount.value = null
  type.value = "income"
}

function deleteTransaction(id) {
  transactions.value = transactions.value.filter(
    item => item.id !== id
  )
}

function clearAll() {
  transactions.value = []
  notificationLog.value = []
}

/* Watchers */
watch(
  transactions,
  (newValue) => {
    localStorage.setItem(
      "transactions",
      JSON.stringify(newValue)
    )
  },
  { deep: true }
)

watch(balance, (newBalance) => {
  if (newBalance < 0) {
    alert("Negative Balance!")
  }
})

watch(isOverBudget, (value) => {
  if (value) {
    notificationLog.value.push(
      "Budget Limit Exceeded!"
    )
  }
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 30px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  margin-bottom: 25px;
  color: #333;
}

.form {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}

input,
select {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

button {
  border: none;
  cursor: pointer;
  padding: 10px 15px;
  border-radius: 6px;
}

.add-btn {
  background: #2563eb;
  color: white;
}

.clear-btn {
  background: #dc2626;
  color: white;
}

.filter {
  margin-bottom: 20px;
}

.summary {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  margin-bottom: 20px;
}

.card {
  background: white;
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
}

.card p {
  font-size: 22px;
  font-weight: bold;
}

.budget-section {
  margin-bottom: 20px;
}

.progress {
  width: 100%;
  height: 20px;
  background: #e5e7eb;
  border-radius: 20px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #22c55e;
  transition: 0.3s;
}

.section {
  background: white;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  margin-top: 20px;
}

.transaction {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid #eee;
  padding: 10px;
  margin-top: 10px;
  border-radius: 8px;
}

.income {
  border-left: 5px solid green;
}

.expense {
  border-left: 5px solid red;
}

.delete-btn {
  background: #ef4444;
  color: white;
  margin-left: 10px;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

ul {
  padding-left: 20px;
}
</style>