<template>
  <div class="main-container">
    <AdminHeader />
    <Navigation @sidebar-toggle="handleSidebarToggle" />
    <div class="bill-management" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
      <!-- Controls header đơn giản -->
      <div class="dashboard-controls">
        <div class="controls-content">
          <div class="controls-right-group">
            <input type="text" v-model="searchQuery" placeholder="Tìm kiếm..." class="search-input" />
            <input type="date" v-model="selectedDate" class="date-filter" @change="fetchBills" />
            <select v-model="selectedMethod" class="status-filter" @change="filterByMethod">
              <option value="">Tất cả phương thức</option>
              <option value="bank_transfer">Quét mã QR</option>
              <option value="cash">Tiền mặt</option>
              <option value="credit_card">Thẻ</option>
            </select>
            <select v-model="selectedStatus" class="status-filter" @change="filterByStatus">
              <option value="">Tất cả trạng thái</option>
              <option value="paid">Đã thanh toán</option>
              <option value="completed">Hoàn thành</option>
            </select>
            <button class="refresh-button" @click="refresh">
              <i class="fas fa-sync-alt"></i> Làm mới
            </button>
          </div>
        </div>
      </div>

      <div class="container">
        <section class="bill-content">
          <!-- Danh sách hóa đơn (dạng bảng) -->
          <div class="bill-list-wrapper">
            <table class="bill-table">
              <thead>
                <tr>
                  <th class="col-id">STT</th>
                  <th class="col-customer">Khách hàng</th>
                  <th class="col-time">Thời gian</th>
                  <th class="col-people">Số người</th>
                  <th class="col-table">Bàn</th>
                  <th class="col-status">Trạng thái</th>
                  <th class="col-method">Phương thức</th>
                  <th class="col-total">Tổng tiền</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(bill, index) in filteredBills" :key="bill.bill_id">              
                  <td class="col-id">{{ index + 1 }}</td>
                  <td class="col-customer">{{ bill.customerName }}</td>
                  <td class="col-time">{{ formatDate(bill.time) }}</td>
                  <td class="col-people">{{ bill.reservation?.num_people || 'N/A' }}</td>
                  <td class="col-table">{{ bill.tableNumber }}</td>
                  <td class="col-status">
                    <span class="status" :class="bill.reservation?.status">
                      {{ statusDisplayNames[bill.reservation?.status] || bill.reservation?.status || 'Không xác định' }}
                    </span>
                  </td>
                  <td class="col-method">
                    <span class="status" :class="bill.payment_method">
                      {{ paymentMethodDisplayNames[bill.payment_method] || 'Không xác định' }}
                    </span>
                  </td>
                  <td class="col-total">{{ formatCurrency(bill.total_amount) }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </div>
    </div>
  </div>
</template>

<script>
import { debounce } from 'lodash';
import axios from 'axios';
import Navigation from '../../components/Navigation.vue';
import AdminHeader from '../../components/AdminHeader.vue';

export default {
  name: 'BillManagement',
  components: {
    Navigation,
    AdminHeader,
  },
  data() {
    return {
      searchQuery: '',
      selectedStatus: '',
      selectedDate: '',
      bills: [],
      isSidebarCollapsed: false,
      statusDisplayNames: {
        paid: 'Đã thanh toán',
        completed: 'Hoàn thành',
      },
      paymentMethodDisplayNames: {
        bank_transfer: 'Quét mã QR',
        cash: 'Tiền mặt',
        credit_card: 'Thẻ',
      },
      selectedMethod: '',
      currentDateTime: '',
      updateDateTimeInterval: null,
    };
  },
  computed: {
    filteredBills() {
      let filtered = this.bills;

      if (this.searchQuery) {
        filtered = filtered.filter(
          (bill) =>
            bill.customerName.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
            bill.tableNumber.toLowerCase().includes(this.searchQuery.toLowerCase()) ||
            this.paymentMethodDisplayNames[bill.payment_method]?.toLowerCase().includes(this.searchQuery.toLowerCase())
        );
      }

      if (this.selectedStatus) {
        filtered = filtered.filter((bill) => bill.reservation?.status === this.selectedStatus);
      }

      if(this.selectedDate) {
        const selectedDate = new Date(this.selectedDate).setHours(0, 0, 0, 0);
        filtered = filtered.filter((bill) => {
          const billDate = new Date(bill.time).setHours(0, 0, 0, 0);
          return billDate === selectedDate;
        });
      }
      
      if (this.selectedMethod) {
        filtered = filtered.filter((bill) => bill.payment_method === this.selectedMethod);
      }
      

      return filtered;
    },
  },
  created() {
    this.debouncedSearch = debounce(this.search, 300);
    this.fetchBills();
    this.updateDateTime();
    this.updateDateTimeInterval = setInterval(this.updateDateTime, 60000);
  },
  beforeDestroy() {
    clearInterval(this.updateDateTimeInterval);
  },
  methods: {
    handleSidebarToggle(isCollapsed) {
      this.isSidebarCollapsed = isCollapsed;
    },
    refresh() {
      window.location.reload();
    },
    async fetchBills() {
        try {
          const token = localStorage.getItem('token');
          const response = await axios.get('http://localhost:3000/bill/all/day', {
            headers: {
              Authorization: `Bearer ${token}`,
            },
          });
          console.log(response.data);
  
          this.bills = response.data.map((bill) => ({
            ...bill,
            customerName: bill.reservation.customer?.name || 'Khách hàng không xác định',
            tableNumber: bill.reservation.details?.length
            ? bill.reservation.details.map((detail) => detail.table_id).join(', ')
            : 'Chưa xác định',
          }));
          console.log(this.bills);
        } catch (error) {
          console.error('Error fetching bills:', error);
        }
    },
    search() {
      // Trigger filtering via computed property
    },
    filterByStatus() {
      // Trigger filtering via computed property
    },
    filterByMethod() {
      // Trigger filtering via computed property
    },
    formatDate(dateString) {
      const date = new Date(dateString);
      return date.toLocaleString('vi-VN', {
        day: '2-digit',
        month: '2-digit',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
      });
    },
    formatCurrency(amount) {
      return new Intl.NumberFormat('vi-VN', {
        style: 'currency',
        currency: 'VND',
      }).format(amount);
    },
    updateDateTime() {
      this.currentDateTime = new Date().toLocaleString("vi-VN", {
        weekday: "short",
        day: "numeric",
        month: "short",
        year: "numeric",
        hour: "numeric",
        minute: "numeric"
      });
    },
  },
};
</script>

<style scoped>
.main-container {
  display: flex;
  background: #FFF8E7;
  min-height: 100vh;
}

.bill-management {
  flex: 1;
  margin: 0;
  padding: 0;
  background-color: #FFF8E7;
  color: #3B2F2F;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding-right: 20px;
  transition: all 0.3s ease;
  margin-left: 250px; /* Để sidebar có đủ không gian */
  margin-top: 70px; /* Thêm margin-top để tránh bị header che */
}

.bill-management.sidebar-collapsed {
  margin-left: 70px; /* Khi sidebar thu gọn */
}

/* Controls header đơn giản */
.dashboard-controls {
  background: #FFF8E7;
  padding: 1rem 2rem;
  margin: 0;
  transition: all 0.3s ease;
}

.controls-content {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  width: 100%;
}

.controls-right-group {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.search-input,
.status-filter,
.date-filter {
  padding: 0.6rem 0.8rem;
  border: 1px solid rgba(139, 94, 60, 0.5);
  border-radius: 8px;
  background: rgba(255, 248, 231, 0.9);
  color: #3B2F2F;
  font-size: 0.9rem;
  transition: all 0.3s ease;
  font-weight: 500;
  min-height: 40px;
  box-sizing: border-box;
}

.search-input {
  width: 200px;
}

.status-filter {
  width: 160px;
}

.date-filter {
  width: 150px;
}

.search-input:focus,
.status-filter:focus,
.date-filter:focus {
  border-color: #E7C27D;
  outline: none;
  background: #FFF8E7;
  box-shadow: 0 0 0 3px rgba(231, 194, 125, 0.3);
}

.refresh-button {
  padding: 0.6rem 1.2rem;
  border: none;
  border-radius: 8px;
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  font-weight: 600;
  box-shadow: 0 2px 8px rgba(107, 66, 38, 0.2);
  border: 1px solid #E7C27D;
  background: #E7C27D;
  color: #6B4226;
  white-space: nowrap;
  min-height: 40px;
}

.refresh-button:hover {
  background: #F5E3B3;
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(231, 194, 125, 0.4);
}

.container {
  width: 100%;
  display: flex;
  justify-content: center;
  margin: 20px;
}

.bill-content {
  width: 100%;
}

.bill-list-wrapper {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  width: 100%;
}

.bill-table {
  width: 100%;
  border-collapse: collapse;
  background: rgba(255, 248, 231, 0.5);
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(231, 194, 125, 0.3);
  box-shadow: 0 4px 15px rgba(107, 66, 38, 0.2);
  font-size: 16px;
}

.bill-table thead {
  background: rgba(139, 94, 60, 0.3);
}

.bill-table th,
.bill-table td {
  padding: 15px 20px;
  height: 50px;
  text-align: left;
  border-bottom: 1px solid rgba(231, 194, 125, 0.3);
  border-right: 1px solid rgba(231, 194, 125, 0.3);
  text-align: center;
  font-weight: 500;
}

.bill-table th:last-child,
.bill-table td:last-child {
  border-right: none;
}

.bill-table th {
  font-weight: bold;
  color: #6B4226;
  font-size: 16px;
}

/* Cố định chiều rộng cho từng cột với kích thước lớn hơn */
.col-id {
  width: 80px;
}

.col-customer {
  width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.col-time {
  width: 200px;
  white-space: nowrap;
}

.col-people {
  width: 100px;
}

.col-table {
  width: 120px;
  white-space: nowrap;
}

.col-status {
  width: 150px;
  white-space: nowrap;
}

.col-method {
  width: 150px;
  white-space: nowrap;
}

.col-total {
  width: 150px;
  white-space: nowrap;
}

/* Đảm bảo các ô trong tbody khớp với thead */
.bill-table td {
  vertical-align: middle;
}

.bill-table td.col-status .status,
.bill-table td.col-method .status {
  font-weight: bold;
  padding: 8px 12px;
  border-radius: 12px;
  font-size: 14px;
}

/* Màu sắc trạng thái */
.status.paid {
  color: #388E3C;
  background-color: rgba(56, 142, 60, 0.1);
}

.status.completed {
  color: #6B4226;
  background-color: rgba(107, 66, 38, 0.1);
  opacity: 0.7;
}

/* Màu sắc phương thức thanh toán */
.status.bank_transfer {
  color: #1976D2;
  background-color: rgba(25, 118, 210, 0.1);
}

.status.cash {
  color: #F57C00;
  background-color: rgba(245, 124, 0, 0.1);
}

.status.credit_card {
  color: #7B1FA2;
  background-color: rgba(123, 31, 162, 0.1);
}

/* Hiệu ứng hover cho hàng */
.bill-table tbody tr {
  transition: background-color 0.3s ease;
}

.bill-table tbody tr:hover {
  background: rgba(231, 194, 125, 0.2);
}

/* Custom scrollbar */
.bill-list-wrapper::-webkit-scrollbar {
  width: 8px;
}

.bill-list-wrapper::-webkit-scrollbar-track {
  background: rgba(231, 194, 125, 0.1);
  border-radius: 4px;
}

.bill-list-wrapper::-webkit-scrollbar-thumb {
  background: #E7C27D;
  border-radius: 4px;
}

.bill-list-wrapper::-webkit-scrollbar-thumb:hover {
  background: #8B5E3C;
}

/* Responsive design */
@media (max-width: 1200px) {
  .controls-right-group {
    gap: 0.8rem;
  }
  
  .search-input {
    width: 180px;
  }
  
  .status-filter {
    width: 140px;
  }
  
  .date-filter {
    width: 140px;
  }
}

@media (max-width: 1024px) {
  .controls-right-group {
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 1rem;
  }
  
  .bill-container {
    gap: 30px;
  }
}

@media (max-width: 768px) {
  .bill-management {
    margin-left: 0 !important;
    padding-right: 10px;
    margin-top: 60px; /* Giảm margin-top trên mobile */
  }
  
  .container {
    margin: 20px 10px;
  }
  
  .bill-list-wrapper {
    padding: 10px;
  }
  
  .bill-table {
    font-size: 14px;
  }
  
  .bill-table th,
  .bill-table td {
    padding: 10px 12px;
  }
  
  .dashboard-controls {
    padding: 1rem;
  }
  
  .controls-right-group {
    flex-direction: column;
    width: 100%;
    gap: 0.8rem;
  }
  
  .search-input,
  .status-filter,
  .date-filter {
    width: 100%;
  }
  
  .refresh-button {
    width: 100%;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .container {
    margin: 15px 5px;
  }
  
  .bill-table {
    font-size: 12px;
  }
  
  .bill-table th,
  .bill-table td {
    padding: 8px 10px;
  }
  
  .bill-management {
    padding-right: 10px;
    margin-top: 55px;
  }
  
  .refresh-button {
    padding: 0.5rem 1rem;
    font-size: 0.8rem;
  }
}
</style>