# Sistem Pendaftaran Naratel Internet Service Portal

## 📖 Deskripsi Proyek

Sistem ini adalah aplikasi web untuk mengelola pendaftaran layanan internet dengan dashboard manajemen yang komprehensif. Proyek ini dibangun dengan arsitektur modular yang memisahkan frontend dan backend untuk kemudahan maintenance dan scalability.

## 🚀 Fitur Utama

### 🔐 Autentikasi & Otorisasi
- Login dengan JWT Token
- Session management dengan cookie
- Remember me functionality
- Redirect otomatis berdasarkan status login

### 📊 Dashboard Manajemen
- **MyKapten Dashboard** - Portal manajemen utama
- Dashboard analytics dengan visualisasi data
- Real-time metrics dan monitoring
- Interactive charts dan maps

### 🏢 Manajemen Pendaftaran
- **CRUD Registrasi** - Kelola data pendaftar
- **Layanan Digunakan** - Tracking layanan yang digunakan customer
- **Status Lokasi** - Manajemen status coverage area
- **Tahu Layanan** - Informasi awareness layanan
- **Alasan** - Tracking alasan registrasi/pembatalan
- **SOBAT** - Sistem manajemen customer service

## 🏗️ Arsitektur Sistem

```
Project Structure:
├── backend/                    # Backend Services
│   ├── pendaftaran/           # Registration API
│   │   ├── controllers/       # Business Logic
│   │   ├── models/           # Data Models
│   │   ├── routes/           # API Routes
│   │   └── database/         # Database Connection
│   └── users/                # Authentication API
│       ├── src/controllers/  # Auth Controllers
│       ├── middlewares/      # JWT Middleware
│       └── helpers/          # JWT Helper Functions
├── frontend/                  # Frontend Interface
│   ├── assets/               # Static Assets
│   ├── layouts/              # Reusable Templates
│   └── *.php                # Page Components
└── users/                    # Legacy User Module
```

## 🛠️ Tech Stack

### Backend
- **PHP** - Server-side scripting
- **Bramus Router** - RESTful routing
- **Illuminate Database** - Eloquent ORM
- **Firebase JWT** - Token authentication
- **Composer** - Dependency management

### Frontend
- **HTML/CSS/JavaScript** - Core web technologies
- **Bootstrap** - UI Framework
- **Chart.js** - Data visualization
- **jQuery** - DOM manipulation
- **Font Awesome/Iconify** - Icon libraries

### Database
- **MySQL/MariaDB** - Primary database
- **Eloquent ORM** - Database abstraction

## ⚙️ Konfigurasi & Instalasi

### Prerequisites
- PHP 8.0+
- MySQL/MariaDB
- Composer
- Web server (Apache/Nginx)

### Langkah Instalasi

1. **Clone Repository**
```bash
git clone https://github.com/FarrelArka/pendaftaran.git
cd pendaftaran
```

2. **Install Dependencies**
```bash
# Install backend dependencies
cd backend/pendaftaran
composer install

cd ../users
composer install
```

3. **Database Configuration**
- Setup database connection di `backend/*/database/connection.php`
- Import database schema
- Configure environment variables

4. **Web Server Setup**
- Configure virtual host untuk serve frontend
- Setup API endpoints untuk backend services

## 🔧 API Endpoints

### Authentication API (Port 8000)
```
POST /login          - User authentication
POST /register       - User registration
GET  /test          - Health check
```

### Registration API
```
# Registrasi CRUD
GET    /registrasi              - Get all registrations
POST   /registrasi              - Create registration
GET    /registrasi/{id}         - Get registration by ID
PUT    /registrasi/update/{id}  - Update registration
DELETE /registrasi/{id}         - Delete registration

# Layanan Digunakan CRUD
GET    /layanan-digunakan       - Get all services used
POST   /layanan-digunakan       - Create service usage
PUT    /layanan-digunakan/update/{id}  - Update service usage
DELETE /layanan-digunakan/{id}  - Delete service usage

# Status Lokasi CRUD  
GET    /status-lokasi           - Get location status
POST   /status-lokasi           - Create location status
PUT    /status-lokasi/update/{id}  - Update location status
DELETE /status-lokasi/{id}      - Delete location status

# Dan endpoints lainnya untuk Tahu Layanan, Alasan, SOBAT
```

## 🔒 Security Features

- **JWT Authentication** - Secure token-based auth
- **CORS Configuration** - Cross-origin resource sharing
- **Input Validation** - Server-side validation
- **Password Hashing** - Secure password storage
- **Session Security** - Secure cookie handling

## 📱 Frontend Features

### Pages
- `login.php` - Authentication page
- `dashboard.php` - Main dashboard with analytics
- `register.php` - User registration
- `pendaftar.php` - Registration management
- `layananDigunakan.php` - Service usage tracking
- `statusLokasi.php` - Location status management
- `tahuLayanan.php` - Service awareness tracking
- `alasan.php` - Reason management

### Components
- Responsive design dengan Bootstrap
- Interactive charts dan visualizations
- Real-time data updates
- Mobile-friendly interface

## 📈 Dashboard Analytics

Dashboard menyediakan:
- **Metrics Overview** - KPI dan statistik utama
- **Charts & Graphs** - Visualisasi data pendaftar
- **Geographic Maps** - Distribusi lokasi customer
- **Real-time Updates** - Data terkini dengan refresh otomatis

## 🤝 Development Team

- **FarrelArka** - Lead Developer (Registration API)
- **Juan Felix** - Backend Developer (Authentication System)

## 📄 License

MIT License - Bebas digunakan dan dimodifikasi

## 🚀 Getting Started

1. Setup database dan dependencies
2. Configure environment variables
3. Start web server untuk frontend
4. Start API server untuk backend (port 8000 untuk auth)
5. Access aplikasi via browser
6. Login dengan credentials yang valid

## 📞 Support

Untuk pertanyaan atau dukungan teknis, silakan hubungi development team atau buat issue di repository ini.

---

**Naratel Internet Service Portal** - Streamlined Registration Management System