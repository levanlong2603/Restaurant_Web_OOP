<template>
  <div class="main-container">
    <AdminHeader />
    <Navigation @sidebar-toggle="handleSidebarToggle" />
    <div class="reservation-management" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
      <!-- Header đơn giản với các phần tử điều khiển -->
      <div class="dashboard-controls">
        <div class="controls-content">
          <div class="controls-right-group">
            <select v-model="table_id" class="status-filter">
              <option value="" disabled>Chọn bàn</option>
              <option v-for="table in tables" :key="table.table_id" :value="table.table_id">Bàn {{ table.table_id }}</option>
            </select>
            <button class="refresh-button" @click="refresh">
              <i class="fas fa-sync-alt"></i> Làm mới
            </button>
          </div>
        </div>
      </div>

      <div class="container">
        <div class="order-container">
          <div class="menu-section">
            <MenuDetail 
              :reservation="reservation"
              @update:cartItems="updateCartItems"
              :localCartItems="cartItems"
            />
          </div>
          <div class="order-section">
            <OrderDetail 
              :reservation="reservation"
              :cartItems="cartItems"
              @update:cartItems="updateCartItems"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
  
<script>
import axios from 'axios';
import MenuDetail from '../../components/MenuDetail.vue';
import OrderDetail from '../../components/OrderDetail.vue';
import Navigation from '../../components/Navigation.vue';
import AdminHeader from '../../components/AdminHeader.vue';

export default {
  name: 'OrderManagement',
  components: {
    MenuDetail,
    OrderDetail,
    Navigation,
    AdminHeader,
  },
  data() {
    return {
      tables: [],
      table_id: '',
      reservation_id: '',
      cartItems: [],
      reservation: null,
      isSidebarCollapsed: false,
      currentDateTime: '',
      updateDateTimeInterval: null,
    };
  },
  mounted() {
    document.documentElement.style.backgroundColor = '#FFF8E7';
    this.fetchTables();
    this.fetchReservation();
    this.updateDateTime();
    this.updateDateTimeInterval = setInterval(this.updateDateTime, 60000);
    console.log("fetch table:", this.tables);
  },
  beforeDestroy() {
    clearInterval(this.updateDateTimeInterval);
  },
  methods: {
    handleSidebarToggle(isCollapsed) {
      this.isSidebarCollapsed = isCollapsed;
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
    async fetchTables() {
      try {
        this.reservation_id = '';
        this.table_id = '';
        const response = await axios.get('http://localhost:3000/table/served',{
            headers: {
              Authorization: `Bearer ${localStorage.getItem('token')}`,
            },
        });
        console.log(response.data);
        this.tables = response.data['servedTables'];
      } catch (error) {
        console.log('Lỗi khi tải danh sách bàn', 'error');
      }
    },
    async refresh(){
      window.location.reload();
    },
    async fetchReservationId() {
      try {
          const response = await axios.get(`http://localhost:3000/reservation/table/${this.table_id}`, {
              headers: {
              Authorization: `Bearer ${localStorage.getItem('token')}`,
              },
          });
          this.reservation = {
            ...response.data,
            customerName: response.data.customer?.name || 'Khách hàng không xác định',
            tableNumber: response.data.details?.length
                ? response.data.details.map((detail) => detail.table_id).join(', ')
                : 'Chưa xác định',
            };
            // normalize id
            if (this.reservation.id && !this.reservation.reservation_id) {
              this.reservation.reservation_id = this.reservation.id;
            }
            this.$emit('update:reservation_id', this.reservation.reservation_id);
            this.$emit('update:reservation', this.reservation);
      } catch (error) {
        console.log('Lỗi khi tải danh sách đặt bàn', 'error');
      }
    },
    updateCartItems(cartItems) {
      this.cartItems = cartItems;
    },
    async fetchReservation(){
      if (localStorage.getItem('selectedReservation')) {
        const reservation_storage = JSON.parse(localStorage.getItem('selectedReservation'));
        this.reservation = {
          ...reservation_storage,
          customerName: reservation_storage.customer?.name || 'Khách hàng không xác định',
          tableNumber: reservation_storage.details?.length
            ? reservation_storage.details.map((detail) => detail.table_id).join(', ')
            : 'Chưa xác định',
        };
        if (this.reservation.id && !this.reservation.reservation_id) {
          this.reservation.reservation_id = this.reservation.id;
        }
        this.reservation_id = this.reservation.reservation_id;
        if (this.reservation && this.reservation.details.length > 0) {
          this.table_id = reservation_storage.details[0].table_id;
        } else {
          this.table_id = null;
        }
        this.$emit('update:reservation_id', this.reservation_id);
        this.$emit('update:reservation', this.reservation);
        localStorage.removeItem('selectedReservation');
      } else {
        this.reservation_id = null;
      }
    }
  },
  watch: {
    table_id: {
          handler(new_table_id) {
            console.log("table id", new_table_id);
            this.fetchReservationId();
            console.log("reservation_id", this.reservation_id);
          },
          immediate: true,
          deep: true
      }
  },
};
</script>

<style scoped>
.main-container {
  display: flex;
  background: #FFF8E7;
  min-height: 100vh;
}

.reservation-management {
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

.reservation-management.sidebar-collapsed {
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
  gap: 1.5rem;
}


.status-filter {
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
  width: 180px;
}

.status-filter:focus {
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

.order-container {
  display: flex;
  gap: 40px;
  align-items: flex-start;
  width: 100%;
  padding: 0 20px;
}

.menu-section {
  width: 50%;
  display: flex;
}

.order-section {
  width: 50%;
}

/* Responsive design */
@media (max-width: 1200px) {
  .controls-right-group {
    gap: 1rem;
  }
  
  .status-filter {
    width: 160px;
  }
}

@media (max-width: 1024px) {
  .controls-right-group {
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 1rem;
  }
  
  .order-container {
    gap: 30px;
  }
}

@media (max-width: 768px) {
  .reservation-management {
    margin-left: 0 !important;
    padding-right: 10px;
    margin-top: 60px; /* Giảm margin-top trên mobile */
  }
  
  .container {
    margin: 20px 10px;
  }
  
  .order-container {
    flex-direction: column;
    gap: 20px;
    padding: 0 10px;
  }
  
  .menu-section, .order-section {
    width: 100%;
  }
  
  .dashboard-controls {
    padding: 1rem;
  }
  
  .controls-right-group {
    flex-direction: column;
    width: 100%;
    gap: 0.8rem;
  }
  
  .status-filter {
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
  
  .order-container {
    gap: 15px;
  }
  
  .reservation-management {
    padding-right: 10px;
    margin-top: 55px;
  }
  
  .refresh-button {
    padding: 0.5rem 1rem;
    font-size: 0.8rem;
  }
}
</style>