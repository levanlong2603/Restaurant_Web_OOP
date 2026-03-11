<template>
  <header class="admin-header" :class="{ scrolled: isScrolled }">
    <div class="header-container">
      <!-- Logo bên trái -->
      <div class="logo-container">
        <img
          src="@/assets/images/Logo.png"
          alt="Logo Nhà hàng Long Quân An"
          class="header-logo"
        />
        <span class="admin-title"></span>
      </div>

      <!-- Thông tin bên phải -->
      <div class="header-actions">
        <span class="current-time">{{ currentDateTime }}</span>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AdminHeader',
  data() {
    return {
      isScrolled: false,
      currentDateTime: '',
      updateDateTimeInterval: null,
    };
  },
  mounted() {
    window.addEventListener('scroll', this.handleScroll);
    this.updateDateTime();
    this.updateDateTimeInterval = setInterval(this.updateDateTime, 60000);
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll);
    if (this.updateDateTimeInterval) {
      clearInterval(this.updateDateTimeInterval);
    }
  },
  methods: {
    handleScroll() {
      this.isScrolled = window.scrollY > 20;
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
    handleLogout() {
      // Xử lý đăng xuất
      if (confirm('Bạn có chắc chắn muốn đăng xuất?')) {
        // Xóa token, clear storage, etc.
        localStorage.removeItem('adminToken');
        localStorage.removeItem('userInfo');
        
        // Chuyển hướng về trang đăng nhập
        this.$router.push('/admin/login');
      }
    }
  },
};
</script>

<style scoped>
/* ===== ADMIN HEADER ===== */
.admin-header {
  background: linear-gradient(135deg, #6b4226 0%, #8b5e3c 100%);
  padding: 8px 0;
  position: fixed;
  width: 100%;
  top: 0;
  z-index: 1000;
  box-shadow: 0 4px 12px rgba(107, 66, 38, 0.3);
  border-bottom: 2px solid #e7c27d;
  font-family: 'Arial', Tahoma, Geneva, Verdana, sans-serif;
  transition: all 0.3s ease;
}

.header-container {
  max-width: 100%;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
}

/* ===== LOGO & TITLE ===== */
.logo-container {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.header-logo {
  max-width: 45px;
  border: 2px solid #e7c27d;
  border-radius: 8px;
  padding: 2px;
  background: #fff8e7;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.3));
  transition: all 0.3s ease;
}

.header-logo:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(231, 194, 125, 0.3);
}

.admin-title {
  color: #e7c27d;
  font-size: 18px;
  font-weight: 700;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
  letter-spacing: 0.5px;
}

/* ===== HEADER ACTIONS ===== */
.header-actions {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-shrink: 0;
}

.current-time {
  color: #e7c27d;
  font-size: 14px;
  font-weight: 600;
  background: rgba(231, 194, 125, 0.15);
  padding: 8px 16px;
  border-radius: 8px;
  border: 1px solid rgba(231, 194, 125, 0.3);
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
  white-space: nowrap;
  transition: all 0.3s ease;
}

.current-time:hover {
  background: rgba(231, 194, 125, 0.25);
  color: #fff8e7;
}

.logout-btn {
  background: rgba(231, 194, 125, 0.15);
  border: 1px solid #e7c27d;
  color: #e7c27d;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 14px;
  transition: all 0.3s ease;
  letter-spacing: 0.5px;
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.logout-btn:hover {
  background: rgba(231, 194, 125, 0.3);
  color: #fff8e7;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(231, 194, 125, 0.2);
}

/* ===== SCROLL EFFECT ===== */
.admin-header.scrolled {
  padding: 5px 0;
  background: rgba(107, 66, 38, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 4px 10px rgba(107, 66, 38, 0.4);
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .header-container {
    padding: 0 15px;
  }
  
  .header-logo {
    max-width: 40px;
  }
  
  .admin-title {
    font-size: 16px;
  }
  
  .header-actions {
    gap: 15px;
  }
  
  .current-time {
    font-size: 13px;
    padding: 6px 12px;
  }
  
  .logout-btn {
    font-size: 13px;
    padding: 6px 12px;
  }
}

@media (max-width: 480px) {
  .header-container {
    padding: 0 10px;
  }
  
  .logo-container {
    gap: 8px;
  }
  
  .header-logo {
    max-width: 35px;
  }
  
  .admin-title {
    font-size: 14px;
  }
  
  .header-actions {
    gap: 10px;
  }
  
  .current-time {
    font-size: 12px;
    padding: 5px 10px;
  }
  
  .logout-btn {
    font-size: 12px;
    padding: 5px 10px;
  }
  
  .logout-btn i {
    display: none; /* Ẩn icon trên mobile nhỏ */
  }
}

/* Animation cho thời gian */
@keyframes timeUpdate {
  0% { transform: scale(1); }
  50% { transform: scale(1.02); }
  100% { transform: scale(1); }
}

.current-time {
  animation: timeUpdate 0.5s ease;
}
</style>