<template>
  <div class="main-container">
    <AdminHeader />
    <Navigation @sidebar-toggle="handleSidebarToggle" />
    <div class="reservation-management" :class="{ 'sidebar-collapsed': isSidebarCollapsed }">
      <!-- Header đơn giản, đồng bộ với trang -->
      <div class="dashboard-header">
        <div class="header-content">
          <button class="refresh-button" @click="refresh">
            <i class="fas fa-sync-alt"></i> Làm mới
          </button>
        </div>
      </div>

      <div class="container">
        <div class="floor1-container">
          <div class="search-bar with-sidebar-gap">
            <ReservationForm @update:tables="updateTables" @update:reservations="updateReservations"
              @update:mode="updateMode" :reservation_id="reservation_id" :selected_tables="selected_tables" />
          </div>
          <div v-if="mode === 'reservation'" class="reservation-list">
            <ReservationBox :reservations="reservations" @update:mode="updateMode"
              @update:reservation_id="updateReservationID" />
          </div>
          <div v-else-if="mode === 'table'" class="table-layout">
            <Table :tables="tables" :selected_tables="selected_tables"
              @update:newSelectedTables="updateNewSelectedTables" @update:updateTableStatus="updateTableStatus" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import ReservationBox from '../../components/ReservationBox.vue';
import ReservationForm from '../../components/ReservationForm.vue';
import Table from '../../components/Table.vue';
import Navigation from '../../components/Navigation.vue';
import AdminHeader from '../../components/AdminHeader.vue';

export default {
  name: 'Reserve',
  components: {
    ReservationForm,
    Table,
    ReservationBox,
    Navigation,
    AdminHeader,
  },
  data() {
    return {
      tables: [],
      reservations: [],
      mode: 'table',
      reservation_id: null,
      selected_tables: [],
      newSelectedTables: [],
      updateTableStatus: [],
      isSidebarCollapsed: false,
      currentDateTime: '',
      updateDateTimeInterval: null,
    };
  },
  mounted() {
    document.documentElement.style.backgroundColor = '#000';
    this.updateDateTime();
    this.updateDateTimeInterval = setInterval(this.updateDateTime, 60000);
  },
  beforeDestroy() {
    clearInterval(this.updateDateTimeInterval);
  },
  methods: {
    handleSidebarToggle(isCollapsed) {
      console.log('Sidebar is collapsed:', isCollapsed);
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
    refresh() {
      window.location.reload();
    },
    updateTables(tables) {
      this.tables = tables;
    },
    updateReservations(reservations) {
      this.reservations = reservations;
    },
    updateMode(mode) {
      this.mode = mode;
    },
    updateReservationID(reservation_id) {
      this.reservation_id = reservation_id;
      const reservation = this.reservations.find(res => res.reservation_id === reservation_id);
      this.selected_tables = reservation ? reservation.tables : [];
    },
    updateNewSelectedTables(newSelectedTables) {
      this.selected_tables = [...newSelectedTables];
    },
    updateTableStatus(updateTableStatus) {
      this.tables = [...updateTableStatus];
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

.container {
  width: 100%;
  display: flex;
  justify-content: center;
  margin: 20px;
}

.floor1-container {
  display: flex;
  gap: 30px;
  align-items: flex-start;
  width: 100%;
}

.table-layout {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  margin-top: 20px;
}

.reservation-list {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 70%;
}

/* THÊM KHOẢNG CÁCH CHO SEARCH-BAR */
.search-bar.with-sidebar-gap {
  margin-left: 20px; /* Tạo khoảng cách với sidebar */
  padding-left: 10px;
  transition: margin-left 0.3s ease;
}

/* Khi sidebar collapsed, điều chỉnh khoảng cách */
.reservation-management.sidebar-collapsed .search-bar.with-sidebar-gap {
  margin-left: 10px;
  padding-left: 5px;
}

/* HEADER ĐƠN GIẢN - ĐỒNG BỘ VỚI TRANG */
.dashboard-header {
  background: #FFF8E7;
  padding: 1rem 2rem;
  margin: 0;
  transition: all 0.3s ease;
}

.header-content {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 1.5rem;
  width: 100%;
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

/* Responsive design */
@media (max-width: 768px) {
  .reservation-management {
    margin-left: 0 !important;
    padding-right: 10px;
    margin-top: 60px; /* Giảm margin-top trên mobile */
  }
  
  .container {
    margin: 20px 10px;
  }
  
  .floor1-container {
    flex-direction: column;
    gap: 20px;
    align-items: center;
  }
  
  .reservation-list {
    width: 100%;
  }
  
  /* Điều chỉnh khoảng cách trên mobile */
  .search-bar.with-sidebar-gap {
    margin-left: 0;
    padding-left: 0;
    width: 100%;
  }
  
  .header-content {
    flex-direction: column;
    width: 100%;
    gap: 0.8rem;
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
  
  .floor1-container {
    gap: 15px;
  }
  
  .reservation-management {
    padding-right: 10px;
    margin-top: 55px;
  }
  
  .current-time {
    font-size: 0.9rem;
  }
  
  .refresh-button {
    padding: 0.5rem 1rem;
    font-size: 0.8rem;
  }
}
</style>