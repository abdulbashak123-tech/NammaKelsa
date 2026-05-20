# 🛠️ Namma Kelsa (ನಮ್ಮ ಕೆಲಸ)

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-M3-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Namma Kelsa** (Kannada for *"Our Work"*) is a modern, location-based Android application designed to bridge the gap between local service providers (workers such as plumbers, electricians, carpenters, painters, etc.) and customers in their vicinity. 

Built using **Kotlin**, **Jetpack Compose (Material 3)**, and **Supabase**, the app enables seamless service discovery, location mapping via OpenStreetMap, portfolio showcase, and real-time interaction.

---

## 🚀 Features

### 👤 Role-Based Experience
Upon logging in, users select their role, which opens up tailored interfaces:
*   **Customers**: Discover local workers, explore detailed profiles, view work portfolios, and locate them in real-time.
*   **Workers**: Maintain a professional profile, set pricing/skills, and build a portfolio gallery to showcase their work.

### 🔐 Authentication
*   Secure authentication powered by **Supabase Auth**.
*   Supports **Google Sign-In** for frictionless onboarding.
*   Persistent user sessions managed locally using **Jetpack DataStore**.

### 📍 Location & Maps
*   **Interactive Maps**: Powered by **OSMDroid** (OpenStreetMap for Android).
*   **Proximity Search**: Customers can view available workers nearby with real-time location tracking using **Google Play Services Location**.
*   **Accurate Geolocation**: Handles runtime location permissions gracefully with Google Accompanist.

### 🖼️ Worker Portfolio
*   Workers can upload high-quality pictures of their previous work directly into **Supabase Storage**.
*   **Dynamic Gallery**: Beautiful grid display of images loaded efficiently using **Coil**.

---

## 🛠️ Architecture & Tech Stack

The application is built on modern Android development guidelines, leveraging:

*   **Architecture**: MVVM (Model-View-ViewModel) + Clean Architecture principles.
*   **UI Framework**: Jetpack Compose with Material Design 3.
*   **Dependency Injection**: Dagger Hilt (`hilt-android`, `hilt-navigation-compose`) for clean, modular, and testable code.
*   **Asynchronous Programming**: Kotlin Coroutines & Flow for reactive state updates.
*   **Networking & Serialization**: Ktor Client (`ktor-client-android`) combined with Kotlinx Serialization.
*   **Database & Backend**:
    *   **Supabase Postgrest** for database operations.
    *   **Supabase Auth** for user sessions.
    *   **Supabase Storage** for uploading and retrieving images.
    *   **Supabase Realtime** for instant sync.
*   **Map Integration**: OSMDroid (`org.osmdroid:osmdroid-android`) for free, custom maps.

---

## 📂 Codebase Structure

The codebase is organized into clean, functional packages:

```text
com.example.namma_kelsa
│
├── NammaKelsaApplication.kt  # Hilt Application Class
├── MainActivity.kt           # Main Entry Point Activity
│
├── data/                     # Data Layer
│   ├── AuthRepository.kt    # Repository for managing login/signup & Supabase Auth
│   └── Models.kt            # Serialized models (Profile, WorkerProfile)
│
├── di/                       # Dependency Injection (Hilt Modules)
│   ├── SupabaseModule.kt    # Supabase Client instantiation
│   └── StorageModule.kt     # Storage dependencies
│
└── ui/                       # Presentation Layer (Jetpack Compose UI)
    ├── MainNavigation.kt     # App shell & Bottom Bar integration
    ├── NavGraph.kt           # Route mapping (Auth, Customer, Worker paths)
    ├── Screen.kt             # Sealed Class/Interface for routes
    │
    ├── auth/                 # Authentication views
    │   ├── LoginScreen.kt
    │   ├── UserTypeScreen.kt
    │   └── AuthViewModel.kt  # State handling & Google ID token resolution
    │
    ├── customer/             # Customer-specific screens
    │   ├── CustomerHomeScreen.kt   # Map view & Worker lists
    │   ├── CustomerAccountScreen.kt# Profile details & settings
    │   └── WorkerDetailScreen.kt  # Info page for selected workers
    │
    └── splash/               # Startup & Splash screens
        ├── SplashState.kt
        └── SplashViewModel.kt     # Initial auth state and redirection router
```

---

## 🗄️ Database Schema (Supabase / PostgreSQL)

Namma Kelsa utilizes PostgreSQL on Supabase. Below are the recommended table schemas based on the application's models:

### 1. `profiles` Table
Stores basic user details for both Customers and Workers.

```sql
create table public.profiles (
  id uuid references auth.users not null primary key,
  email text not null,
  full_name text,
  user_type text check (user_type in ('customer', 'worker')),
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- Enable Row Level Security (RLS)
alter table public.profiles enable row level security;

-- Policy: Users can read all profiles
create policy "Allow public read access" on public.profiles
  for select using (true);

-- Policy: Users can update their own profile
create policy "Allow individual updates" on public.profiles
  for update using (auth.uid() = id);
```

### 2. `worker_profiles` Table
Stores worker-specific information including skills, pricing, and location.

```sql
create table public.worker_profiles (
  id uuid references public.profiles(id) on delete cascade not null primary key,
  skills text[] not null, -- Array of skills (e.g. {'Plumbing', 'Wiring'})
  bio text,
  pricing_rate numeric,   -- Hourly/Flat rate
  latitude double precision,
  longitude double precision,
  portfolio_images text[], -- Array of image URLs from Supabase Storage
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null
);

alter table public.worker_profiles enable row level security;

create policy "Allow public read access on worker profiles" on public.worker_profiles
  for select using (true);

create policy "Allow individual updates on worker profiles" on public.worker_profiles
  for update using (auth.uid() = id);
```

---

## ⚙️ Setup and Configuration

To get the project running locally, follow these steps:

### 1. Prerequisites
*   **Android Studio** (Meerkat / Ladybug or newer)
*   **JDK 17** configured in Android Studio
*   **Android SDK 36**

### 2. Supabase Configuration
1.  Create a project at [Supabase](https://supabase.com).
2.  Enable **Google Auth** in the Supabase Dashboard under `Authentication -> Providers`.
3.  Create the `profiles` and `worker_profiles` tables as described in the [Database Schema](#-database-schema-supabase--postgresql) section.
4.  Create a Supabase Storage bucket named `worker-portfolios` and make it public (or set appropriate policies for workers to upload and read).

### 3. Add Google Services Config
*   Add your Firebase / Google Sign-in configuration file `google-services.json` inside the `NammaKelsa/app/` directory.

### 4. Local Credentials Setup
Create or update `NammaKelsa/app/local.properties` or set your environment variables to supply Supabase credentials to the build system:

```properties
SUPABASE_URL="https://your-project-id.supabase.co"
SUPABASE_ANON_KEY="your-anon-public-key"
```

### 5. Build and Run
1. Open the project in **Android Studio**.
2. Sync the project with Gradle Files.
3. Select your device/emulator and click **Run**.

---

## 🤝 Contributing

Contributions are welcome! If you find any issues or have suggestions for improvements, feel free to open an issue or submit a pull request.

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
