<script setup lang="ts">
import { ref, onMounted, computed, watch } from 'vue';
import { 
  Coffee, 
  MapPin, 
  Home, 
  Menu as MenuIcon, 
  Search, 
  Wifi, 
  Truck, 
  Package, 
  Phone, 
  Clock, 
  ChevronRight,
  AlertCircle,
  Loader2,
  User,
  LogIn,
  LogOut,
  CreditCard,
  Calendar,
  History,
  Star,
  ShoppingCart,
  Plus,
  Minus,
  Trash2,
  X
} from 'lucide-vue-next';

// --- Constants ---
const API_BASE_URL = "https://uncle-joes-api-505883238808.us-central1.run.app";

// --- State ---
const currentPage = ref('home');
const menuItems = ref<any[]>([]);
const locations = ref<any[]>([]);
const isLoadingMenu = ref(false);
const isLoadingLocations = ref(false);
const menuError = ref<string | null>(null);
const locationError = ref<string | null>(null);

// Member State
const loggedInMember = ref<any>(null);
const loginEmail = ref('');
const loginPassword = ref('');
const loginError = ref<string | null>(null);
const isLoggingIn = ref(false);
const memberProfile = ref<any>(null);
const memberOrders = ref<any[]>([]);
const memberPoints = ref<any>(null);
const isLoadingDashboard = ref(false);
const dashboardError = ref<string | null>(null);

// Cart State
const cartItems = ref<any[]>([]);
const isCartOpen = ref(false);
const isCheckoutPreviewOpen = ref(false);

// Filters & Search
const menuSearch = ref('');
const menuCategory = ref('All');
const menuSize = ref('All');
const locationSearch = ref('');
const locationState = ref('All');
const locationOpenOnly = ref(false);
const locationsVisibleCount = ref(24);

// --- Navigation ---
const setPage = (page: string) => {
  currentPage.value = page;
  window.scrollTo({ top: 0, behavior: 'smooth' });
};

// --- Authentication ---
const handleLogin = async () => {
  if (!loginEmail.value || !loginPassword.value) {
    loginError.value = "Please enter both email and password.";
    return;
  }

  isLoggingIn.value = true;
  loginError.value = null;

  try {
    const response = await fetch(`${API_BASE_URL}/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        email: loginEmail.value,
        password: loginPassword.value
      })
    });

    if (!response.ok) {
      if (response.status === 401) {
        throw new Error("Invalid email or password. Please try again.");
      }
      throw new Error("Login failed. Please try again later.");
    }

    const data = await response.json();
    loggedInMember.value = data.member;
    localStorage.setItem('uncle_joes_member', JSON.stringify(data.member));
    
    // Success - Clear form and go to dashboard
    loginEmail.value = '';
    loginPassword.value = '';
    setPage('dashboard');
  } catch (err: any) {
    loginError.value = err.message;
  } finally {
    isLoggingIn.value = false;
  }
};

const handleLogout = () => {
  loggedInMember.value = null;
  memberProfile.value = null;
  memberOrders.value = [];
  memberPoints.value = null;
  localStorage.removeItem('uncle_joes_member');
  setPage('home');
};

// --- Cart Logic ---
const addToCart = (item: any) => {
  const existing = cartItems.value.find(i => i.id === item.id);
  if (existing) {
    existing.quantity++;
  } else {
    cartItems.value.push({
      id: item.id,
      name: item.name,
      category: item.category,
      size: item.size,
      price: item.price,
      quantity: 1
    });
  }
  saveCart();
};

const decreaseCartQuantity = (itemId: any) => {
  const existing = cartItems.value.find(i => i.id === itemId);
  if (existing) {
    existing.quantity--;
    if (existing.quantity <= 0) {
      removeFromCart(itemId);
    } else {
      saveCart();
    }
  }
};

const removeFromCart = (itemId: any) => {
  cartItems.value = cartItems.value.filter(i => i.id !== itemId);
  saveCart();
};

const clearCart = () => {
  cartItems.value = [];
  saveCart();
};

const getCartItemQuantity = (itemId: any) => {
  const item = cartItems.value.find(i => i.id === itemId);
  return item ? item.quantity : 0;
};

const saveCart = () => {
  localStorage.setItem('uncle_joes_cart', JSON.stringify(cartItems.value));
};

const restoreCart = () => {
  const saved = localStorage.getItem('uncle_joes_cart');
  if (saved) {
    try {
      cartItems.value = JSON.parse(saved);
    } catch (e) {
      localStorage.removeItem('uncle_joes_cart');
    }
  }
};

const restoreMember = () => {
  const saved = localStorage.getItem('uncle_joes_member');
  if (saved) {
    try {
      loggedInMember.value = JSON.parse(saved);
    } catch (e) {
      localStorage.removeItem('uncle_joes_member');
    }
  }
};

// --- Data Fetching ---
const fetchMenu = async () => {
  if (menuItems.value.length > 0) return;
  isLoadingMenu.value = true;
  menuError.value = null;
  try {
    const response = await fetch(`${API_BASE_URL}/menu`);
    if (!response.ok) throw new Error('Failed to fetch menu items.');
    menuItems.value = await response.json();
  } catch (err: any) {
    menuError.value = err.message || 'Something went wrong fetching the menu.';
  } finally {
    isLoadingMenu.value = false;
  }
};

const fetchLocations = async () => {
  if (locations.value.length > 0) return;
  isLoadingLocations.value = true;
  locationError.value = null;
  try {
    const response = await fetch(`${API_BASE_URL}/locations`);
    if (!response.ok) throw new Error('Failed to fetch store locations.');
    locations.value = await response.json();
  } catch (err: any) {
    locationError.value = err.message || 'Something went wrong fetching locations.';
  } finally {
    isLoadingLocations.value = false;
  }
};

const fetchDashboardData = async () => {
  if (!loggedInMember.value) return;
  
  isLoadingDashboard.value = true;
  dashboardError.value = null;
  const memberId = loggedInMember.value.id;

  try {
    const [profileRes, ordersRes, pointsRes] = await Promise.all([
      fetch(`${API_BASE_URL}/members/${memberId}`),
      fetch(`${API_BASE_URL}/members/${memberId}/orders`),
      fetch(`${API_BASE_URL}/members/${memberId}/points`)
    ]);

    if (!profileRes.ok || !ordersRes.ok || !pointsRes.ok) {
      throw new Error("Failed to load some dashboard data.");
    }

    const [profile, orders, points] = await Promise.all([
      profileRes.json(),
      ordersRes.json(),
      pointsRes.json()
    ]);

    memberProfile.value = profile;
    memberOrders.value = orders;
    memberPoints.value = points;
  } catch (err: any) {
    dashboardError.value = err.message || "An error occurred while loading your dashboard.";
  } finally {
    isLoadingDashboard.value = false;
  }
};

// Initial data load 
onMounted(() => {
  restoreMember();
  restoreCart();
});

// Watch current page to trigger fetch
watch(currentPage, (newPage) => {
  if (newPage === 'menu') fetchMenu();
  if (newPage === 'locations') fetchLocations();
  if (newPage === 'dashboard') fetchDashboardData();
  if (newPage === 'login' && loggedInMember.value) setPage('dashboard');
});

// --- Formatting Helpers ---
const formatPrice = (price: any) => {
  if (price === null || price === undefined) return 'Price unavailable';
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(price);
};

const formatCalories = (cals: any) => {
  if (cals === null || cals === undefined) return 'Calories unavailable';
  return `${cals} cal`;
};

const formatDate = (dateStr: string) => {
  if (!dateStr) return 'Date unavailable';
  return new Date(dateStr).toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric'
  });
};

const formatTime = (timeNum: any) => {
  if (timeNum === null || timeNum === undefined) return null;
  const timeStr = timeNum.toString().padStart(3, '0'); // handle 730 as "730"
  let hours = 0;
  let mins = 0;
  
  if (timeStr.length === 3) {
    hours = parseInt(timeStr.substring(0, 1));
    mins = parseInt(timeStr.substring(1));
  } else {
    hours = parseInt(timeStr.substring(0, 2));
    mins = parseInt(timeStr.substring(2));
  }

  const ampm = hours >= 12 ? 'PM' : 'AM';
  const displayHours = hours % 12 || 12;
  const displayMins = mins.toString().padStart(2, '0');
  
  return `${displayHours}:${displayMins} ${ampm}`;
};

const formatHours = (open: any, close: any) => {
  if (open === 0 && close === 0) return 'Closed';
  const openTime = formatTime(open);
  const closeTime = formatTime(close);
  if (!openTime || !closeTime) return 'Hours unavailable';
  return `${openTime} - ${closeTime}`;
};

const getAddress = (loc: any) => {
  if (!loc) return 'Address unavailable';
  const parts = [
    loc.address_one,
    loc.address_two,
    loc.city ? `${loc.city},` : null,
    loc.state,
    loc.zip_code
  ].filter(p => p && p !== 'null');
  
  return parts.length > 0 ? parts.join(' ') : 'Address unavailable';
};

// --- Computed Logic ---

// Menu Logic
const menuCategories = computed(() => {
  const cats = new Set(menuItems.value.map(item => item.category || 'Uncategorized'));
  return ['All', ...Array.from(cats)].sort();
});

const menuSizes = computed(() => {
  const sizes = new Set(menuItems.value.map(item => item.size).filter(Boolean));
  return ['All', ...Array.from(sizes)].sort();
});

const filteredMenuItems = computed(() => {
  return menuItems.value.filter(item => {
    const searchStr = menuSearch.value.toLowerCase();
    const matchesSearch = menuSearch.value === '' || 
      item.name?.toLowerCase().includes(searchStr) ||
      item.category?.toLowerCase().includes(searchStr) ||
      item.size?.toLowerCase().includes(searchStr);
    
    const matchesCategory = menuCategory.value === 'All' || item.category === menuCategory.value;
    const matchesSize = menuSize.value === 'All' || item.size === menuSize.value;
    
    return matchesSearch && matchesCategory && matchesSize;
  });
});

// Locations Logic
const locationStates = computed(() => {
  const states = new Set(locations.value.map(loc => loc.state).filter(s => s));
  return ['All', ...Array.from(states)].sort();
});

const filteredLocations = computed(() => {
  return locations.value.filter(loc => {
    const searchStr = locationSearch.value.toLowerCase();
    const address = getAddress(loc).toLowerCase();
    const storeName = `${loc.city || ''} House`.toLowerCase();
    
    const matchesSearch = locationSearch.value === '' || 
      loc.city?.toLowerCase().includes(searchStr) ||
      loc.state?.toLowerCase().includes(searchStr) ||
      address.includes(searchStr) ||
      storeName.includes(searchStr) ||
      loc.near_by?.toLowerCase().includes(searchStr);
    
    const matchesState = locationState.value === 'All' || loc.state === locationState.value;
    const matchesOpenStatus = !locationOpenOnly.value || loc.open_for_business;
    
    return matchesSearch && matchesState && matchesOpenStatus;
  });
});

const visibleLocations = computed(() => {
  return filteredLocations.value.slice(0, locationsVisibleCount.value);
});

const showMoreLocations = () => {
  locationsVisibleCount.value += 24;
};

// Utilities
const getTodayHours = (loc: any) => {
  const days = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
  const today = days[new Date().getDay()];
  const open = loc[`hours_${today}_open`];
  const close = loc[`hours_${today}_close`];
  return formatHours(open, close);
};

// Cart Calculations
const cartTotalItems = computed(() => cartItems.value.reduce((sum, item) => sum + item.quantity, 0));
const cartSubtotal = computed(() => cartItems.value.reduce((sum, item) => sum + (item.price * item.quantity), 0));
const cartTax = computed(() => cartSubtotal.value * 0.07);
const cartTotal = computed(() => cartSubtotal.value + cartTax.value);

</script>

<template>
  <div class="min-h-screen bg-stone-50 font-sans text-stone-900">
    <!-- Navigation Bar -->
    <nav class="sticky top-0 z-50 bg-white border-b border-stone-200 shadow-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <!-- Logo -->
          <div 
            class="flex items-center cursor-pointer group" 
            @click="setPage('home')"
            id="nav-logo"
          >
            <div class="p-2 bg-amber-900 rounded-lg text-white mr-3 group-hover:bg-amber-800 transition-colors">
              <Coffee size="24" />
            </div>
            <span class="font-bold text-xl tracking-tight text-amber-900 uppercase hidden sm:block">
              Uncle Joe's <span class="text-stone-500 font-light">Coffee Co.</span>
            </span>
          </div>

          <!-- Desktop Menu -->
          <div class="flex items-center space-x-1 sm:space-x-4">
            <button 
              v-for="page in ['home', 'menu', 'locations']" 
              :key="page"
              @click="setPage(page)"
              :id="`nav-link-${page}`"
              :class="[
                'px-4 py-2 rounded-full text-sm font-medium transition-all duration-200 uppercase tracking-wider',
                currentPage === page 
                  ? 'bg-amber-900 text-white shadow-md' 
                  : 'text-stone-600 hover:bg-stone-100 hover:text-amber-900'
              ]"
            >
              {{ page }}
            </button>
            
            <!-- Auth Link -->
            <button 
              v-if="!loggedInMember"
              @click="setPage('login')"
              id="nav-link-login"
              :class="[
                'px-4 py-2 rounded-full text-sm font-medium transition-all duration-200 uppercase tracking-wider flex items-center',
                currentPage === 'login' 
                  ? 'bg-amber-900 text-white shadow-md' 
                  : 'text-stone-600 hover:bg-stone-100 hover:text-amber-900 border border-stone-200'
              ]"
            >
              <User size="16" class="mr-2" /> Login
            </button>
            <div v-else class="flex items-center space-x-2">
              <button 
                @click="setPage('dashboard')"
                id="nav-link-dashboard"
                :class="[
                  'px-4 py-2 rounded-full text-sm font-medium transition-all duration-200 uppercase tracking-wider flex items-center',
                  currentPage === 'dashboard' 
                    ? 'bg-amber-900 text-white shadow-md' 
                    : 'text-stone-600 hover:bg-stone-100 hover:text-amber-900'
                ]"
              >
                My Account
              </button>
              <button 
                @click="handleLogout"
                id="nav-link-logout"
                class="p-2 text-stone-400 hover:text-red-600 transition-colors"
                title="Logout"
              >
                <LogOut size="20" />
              </button>
            </div>

            <!-- Cart Toggle -->
            <button 
              @click="isCartOpen = true"
              class="relative p-2 bg-stone-100 text-amber-900 rounded-full hover:bg-amber-100 transition-colors"
              id="nav-cart-btn"
            >
              <ShoppingCart size="20" />
              <span v-if="cartTotalItems > 0" class="absolute -top-1 -right-1 w-5 h-5 bg-amber-600 text-white text-[10px] font-bold rounded-full flex items-center justify-center border-2 border-white">
                {{ cartTotalItems }}
              </span>
            </button>
          </div>
        </div>
      </div>
    </nav>

    <!-- Page Content -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      
      <!-- HOME PAGE -->
      <div v-if="currentPage === 'home'" class="space-y-12 animate-in fade-in duration-700" id="page-home">
        <!-- Hero Section -->
        <section class="relative rounded-3xl overflow-hidden bg-amber-900 text-white shadow-2xl min-h-[500px] flex flex-col justify-center">
          <div class="absolute inset-0 opacity-20 bg-[url('https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&q=80&w=2070')] bg-cover bg-center"></div>
          <div class="relative px-8 sm:px-16 py-12 max-w-2xl">
            <h1 class="text-5xl sm:text-6xl font-extrabold leading-tight mb-6">
              Roasted with Love, <br/>
              <span class="text-amber-400">Brewed for You.</span>
            </h1>
            <p class="text-xl text-stone-200 mb-8 leading-relaxed">
              Experience the rich aromas and bold flavors of Uncle Joe's signature blends. 
              Find your favorite drink or visit us at one of our many regional locations.
            </p>
            <div class="flex flex-wrap gap-4">
              <button 
                @click="setPage('menu')"
                class="px-8 py-4 bg-amber-500 hover:bg-amber-400 text-amber-950 font-bold rounded-xl shadow-lg transition-transform active:scale-95 flex items-center"
              >
                Browse Menu <ChevronRight class="ml-2" size="20" />
              </button>
              <button 
                @click="setPage('locations')"
                class="px-8 py-4 bg-white/10 hover:bg-white/20 text-white font-bold rounded-xl border border-white/20 transition-all active:scale-95 flex items-center"
              >
                Find a Store <MapPin class="ml-2" size="20" />
              </button>
            </div>
          </div>
        </section>

        <!-- Brief Features -->
        <section class="grid md:grid-cols-2 gap-8">
          <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-sm hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-orange-100 text-orange-700 rounded-xl flex items-center justify-center mb-6">
              <MenuIcon size="24" />
            </div>
            <h3 class="text-2xl font-bold mb-3">Our Menu</h3>
            <p class="text-stone-600 mb-6 italic">From classic espresso to artisanal pastries, our menu is designed to delight every coffee lover.</p>
            <button @click="setPage('menu')" class="text-amber-900 font-bold hover:underline">Explore all items &rarr;</button>
          </div>
          <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-sm hover:shadow-md transition-shadow">
            <div class="w-12 h-12 bg-stone-100 text-stone-700 rounded-xl flex items-center justify-center mb-6">
              <MapPin size="24" />
            </div>
            <h3 class="text-2xl font-bold mb-3">Our Locations</h3>
            <p class="text-stone-600 mb-6 italic">With dozens of locations near you, Uncle Joe's is always within reach for your daily caffeine fix.</p>
            <button @click="setPage('locations')" class="text-amber-900 font-bold hover:underline">Find nearest store &rarr;</button>
          </div>
        </section>
      </div>

      <!-- MENU PAGE -->
      <div v-else-if="currentPage === 'menu'" class="space-y-8 animate-in fade-in duration-500" id="page-menu">
        <header class="text-center space-y-4">
          <h2 class="text-4xl font-extrabold text-amber-900 uppercase tracking-tighter">Our Menu</h2>
          <p class="text-stone-500 max-w-xl mx-auto">Discover our curated selection of coffee, teas, and bites.</p>
        </header>

        <!-- Menu Filters -->
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-stone-200 space-y-4">
          <div class="flex flex-col md:flex-row gap-4">
            <div class="relative flex-1">
              <Search class="absolute left-3 top-1/2 -translate-y-1/2 text-stone-400" size="18" />
              <input 
                v-model="menuSearch"
                type="text" 
                placeholder="Search menu..." 
                class="w-full pl-10 pr-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none transition-all"
                id="menu-search-input"
              />
            </div>
            <div class="flex gap-4">
              <select 
                v-model="menuCategory"
                class="flex-1 px-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none min-w-[140px]"
                id="menu-category-select"
              >
                <option value="All">All Categories</option>
                <option v-for="cat in menuCategories.filter(c => c !== 'All')" :key="cat" :value="cat">{{ cat }}</option>
              </select>
              <select 
                v-model="menuSize"
                class="flex-1 px-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none min-w-[140px]"
                id="menu-size-select"
              >
                <option value="All">All Sizes</option>
                <option v-for="size in menuSizes.filter(s => s !== 'All')" :key="size" :value="size">{{ size }}</option>
              </select>
            </div>
          </div>
          <div class="flex justify-between items-center text-sm text-stone-500 border-t pt-4">
            <span>Showing {{ filteredMenuItems.length }} items</span>
            <button v-if="menuSearch || menuCategory !== 'All' || menuSize !== 'All'" @click="menuSearch = ''; menuCategory = 'All'; menuSize = 'All'" class="text-amber-900 font-bold hover:underline">Clear Filters</button>
          </div>
        </div>

        <!-- Menu Grid -->
        <div v-if="isLoadingMenu" class="py-20 flex flex-col items-center justify-center text-stone-400 space-y-4" id="menu-loading">
          <Loader2 class="animate-spin" size="48" />
          <p class="font-medium">Steeping the menu...</p>
        </div>

        <div v-else-if="menuError" class="py-20 bg-red-50 border border-red-100 rounded-2xl flex flex-col items-center justify-center text-red-700 space-y-4" id="menu-error">
          <AlertCircle size="48" />
          <p class="font-bold text-lg">Oops! {{ menuError }}</p>
          <button @click="fetchMenu" class="px-6 py-2 bg-red-600 text-white rounded-lg font-medium shadow-sm hover:bg-red-700">Try Again</button>
        </div>

        <div v-else-if="filteredMenuItems.length === 0" class="py-20 text-center space-y-4" id="menu-empty">
          <p class="text-2xl font-bold text-stone-400">No items found matching your filters.</p>
          <button @click="menuSearch = ''; menuCategory = 'All'; menuSize = 'All'" class="px-6 py-2 bg-stone-200 text-stone-700 rounded-lg hover:bg-stone-300 transition-colors">Reset Selection</button>
        </div>

        <div v-else class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="menu-items-grid">
          <div 
            v-for="item in filteredMenuItems" 
            :key="item.id" 
            class="group bg-white rounded-2xl border border-stone-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 overflow-hidden flex flex-col"
            id="menu-item-card"
          >
            <div class="h-4 w-full bg-amber-900/10 group-hover:bg-amber-900 transition-colors"></div>
            <div class="p-6 space-y-4 flex-1 flex flex-col">
              <div class="flex justify-between items-start gap-2">
                <span class="px-2 py-1 bg-amber-50 text-amber-900 text-[10px] font-bold uppercase rounded-md border border-amber-100">
                  {{ item.category || 'Uncategorized' }}
                </span>
                <span class="text-lg font-bold text-amber-950">{{ formatPrice(item.price) }}</span>
              </div>
              
              <div class="space-y-1">
                <h4 class="text-lg font-bold text-stone-900 group-hover:text-amber-900 transition-colors">{{ item.name }}</h4>
                <p class="text-xs text-stone-500 flex items-center">
                  <span class="mr-2">{{ item.size || 'Standard Size' }}</span>
                  <span class="w-1 h-1 bg-stone-300 rounded-full mr-2"></span>
                  <span>{{ formatCalories(item.calories) }}</span>
                </p>
              </div>
            </div>
            <div class="p-4 border-t border-stone-50 bg-stone-50/50">
              <div v-if="getCartItemQuantity(item.id) > 0" class="flex items-center justify-between bg-white border border-amber-900 rounded-lg overflow-hidden h-10">
                <button 
                  @click="decreaseCartQuantity(item.id)"
                  class="w-10 h-full flex items-center justify-center hover:bg-amber-50 text-amber-900 transition-colors"
                >
                  <Minus size="14" />
                </button>
                <span class="font-bold text-amber-900">{{ getCartItemQuantity(item.id) }}</span>
                <button 
                  @click="addToCart(item)"
                  class="w-10 h-full flex items-center justify-center hover:bg-amber-50 text-amber-900 transition-colors"
                >
                  <Plus size="14" />
                </button>
              </div>
              <button 
                v-else
                @click="addToCart(item)"
                class="w-full py-2 bg-white text-stone-600 border border-stone-200 rounded-lg text-sm font-bold uppercase tracking-wider hover:bg-amber-900 hover:text-white transition-all flex items-center justify-center"
              >
                <Plus size="16" class="mr-2" /> Add to Cart
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- LOGIN PAGE -->
      <div v-else-if="currentPage === 'login'" class="max-w-md mx-auto py-12 animate-in fade-in duration-500" id="page-login">
        <div class="bg-white p-8 rounded-3xl shadow-xl border border-stone-200 space-y-8">
          <div class="text-center space-y-2">
            <div class="w-16 h-16 bg-amber-100 text-amber-900 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <LogIn size="32" />
            </div>
            <h2 class="text-3xl font-bold text-amber-900">Member Login</h2>
            <p class="text-stone-500">Welcome back to the Coffee Club!</p>
          </div>

          <form @submit.prevent="handleLogin" class="space-y-6">
            <div class="space-y-2">
              <label for="email" class="text-sm font-bold text-stone-700 uppercase tracking-wider">Email Address</label>
              <input 
                v-model="loginEmail"
                type="text" 
                id="email"
                required
                placeholder="email@example.com"
                class="w-full px-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none transition-all"
              />
            </div>
            <div class="space-y-2">
              <label for="password" class="text-sm font-bold text-stone-700 uppercase tracking-wider">Password</label>
              <input 
                v-model="loginPassword"
                type="password" 
                id="password"
                required
                placeholder="••••••••"
                class="w-full px-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none transition-all"
              />
            </div>

            <div v-if="loginError" class="p-4 bg-red-50 border border-red-100 rounded-xl text-red-700 text-sm flex items-start" id="login-error-msg">
              <AlertCircle size="18" class="mr-2 shrink-0 mt-0.5" />
              <span>{{ loginError }}</span>
            </div>

            <button 
              type="submit" 
              :disabled="isLoggingIn"
              class="w-full py-4 bg-amber-900 text-white font-extrabold rounded-xl shadow-lg hover:bg-amber-800 disabled:bg-stone-300 disabled:cursor-not-allowed transition-all flex items-center justify-center"
              id="btn-login-submit"
            >
              <Loader2 v-if="isLoggingIn" class="animate-spin mr-2" size="20" />
              {{ isLoggingIn ? 'Logging in...' : 'Sign In' }}
            </button>
          </form>

          <div class="text-center pt-4 border-t border-stone-100">
            <p class="text-xs text-stone-400">
              Test Account: <strong class="text-stone-600">haley.campbell@fakegmail.com</strong><br/>
              Password: <strong class="text-stone-600">Coffee123!</strong>
            </p>
          </div>
        </div>
      </div>

      <!-- DASHBOARD PAGE -->
      <div v-else-if="currentPage === 'dashboard'" class="space-y-8 animate-in fade-in duration-500" id="page-dashboard">
        <div v-if="!loggedInMember" class="text-center py-20 space-y-6">
          <User size="64" class="mx-auto text-stone-300" />
          <h2 class="text-3xl font-bold text-stone-900">Authentication Required</h2>
          <p class="text-stone-500 max-w-md mx-auto">Please log in to view your dashboard, check your points, and see your order history.</p>
          <button @click="setPage('login')" class="px-8 py-3 bg-amber-900 text-white font-bold rounded-xl shadow-md">Go to Login</button>
        </div>

        <div v-else class="space-y-8">
          <div v-if="isLoadingDashboard" class="py-20 flex flex-col items-center justify-center text-stone-400 space-y-4">
            <Loader2 class="animate-spin" size="48" />
            <p class="font-medium text-lg">Brewing your personal dashboard...</p>
          </div>

          <div v-else-if="dashboardError" class="py-20 bg-red-50 border border-red-100 rounded-2xl flex flex-col items-center justify-center text-red-700 space-y-4">
            <AlertCircle size="48" />
            <p class="font-bold text-lg">{{ dashboardError }}</p>
            <button @click="fetchDashboardData" class="px-6 py-2 bg-red-600 text-white rounded-lg font-medium shadow-sm hover:bg-red-700">Try Again</button>
          </div>

          <div v-else class="space-y-8">
            <!-- Dashboard Header / Welcome -->
            <div class="bg-amber-900 rounded-3xl p-8 sm:p-12 text-white shadow-xl relative overflow-hidden">
              <div class="absolute top-0 right-0 p-8 opacity-10">
                <Coffee size="200" />
              </div>
              <div class="relative z-10 flex flex-col md:flex-row justify-between items-start md:items-center gap-8">
                <div class="space-y-2">
                  <span class="text-amber-400 font-bold uppercase tracking-widest text-sm">Welcome Back</span>
                  <h2 class="text-4xl sm:text-5xl font-extrabold" id="member-welcome-name">
                    Hey, {{ memberProfile?.first_name || 'Coffee Lover' }}!
                  </h2>
                  <p class="text-amber-100/80 max-w-md">It's a great day for a fresh brew. We're happy to have you back in the club.</p>
                </div>

                <!-- Points Highlight Card -->
                <div class="bg-white/10 backdrop-blur-md border border-white/20 p-6 rounded-2xl text-center min-w-[200px]" id="points-card">
                  <div class="flex items-center justify-center text-amber-400 mb-2">
                    <Star size="24" fill="currentColor" />
                  </div>
                  <div class="text-3xl font-extrabold" id="points-balance-text">
                    {{ memberPoints?.points_balance || 0 }}
                  </div>
                  <div class="text-[10px] font-bold uppercase tracking-widest text-amber-200">
                    Coffee Club Points
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
              <!-- Sidebar: Member Profile -->
              <div class="space-y-6">
                <h3 class="text-xl font-bold text-stone-900 flex items-center">
                  <User size="20" class="mr-2 text-amber-900" /> Profile Information
                </h3>
                <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-sm space-y-6" id="member-profile-section">
                  <div class="space-y-4">
                    <div class="flex items-center space-x-4">
                      <div class="w-12 h-12 bg-stone-100 rounded-full flex items-center justify-center text-stone-500 font-bold text-lg">
                        {{ memberProfile?.first_name?.[0] }}{{ memberProfile?.last_name?.[0] }}
                      </div>
                      <div>
                        <div class="font-bold text-stone-900">{{ memberProfile?.first_name }} {{ memberProfile?.last_name }}</div>
                        <div class="text-xs text-stone-500">{{ memberProfile?.email }}</div>
                      </div>
                    </div>
                    
                    <div v-if="memberProfile?.phone_number" class="flex items-center text-sm text-stone-600">
                      <Phone size="14" class="mr-3 text-stone-400" />
                      {{ memberProfile.phone_number }}
                    </div>
                  </div>

                  <!-- Home Store -->
                  <div v-if="memberProfile?.home_store" class="pt-6 border-t border-stone-100 space-y-3">
                    <div class="text-xs font-bold text-stone-400 uppercase tracking-widest">Home Store</div>
                    <div class="p-4 bg-stone-50 rounded-xl border border-stone-100 space-y-2">
                      <div class="font-bold text-amber-900 text-sm">{{ memberProfile.home_store.city }} House</div>
                      <p class="text-xs text-stone-500 leading-tight">{{ getAddress(memberProfile.home_store) }}</p>
                      <button @click="setPage('locations')" class="text-[10px] font-bold text-amber-700 hover:underline">Store details &rarr;</button>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Main: Order History -->
              <div class="lg:col-span-2 space-y-6">
                <h3 class="text-xl font-bold text-stone-900 flex items-center">
                  <History size="20" class="mr-2 text-amber-900" /> Order History
                </h3>

                <div v-if="memberOrders.length === 0" class="bg-white p-12 rounded-2xl border border-dashed border-stone-300 text-center space-y-2" id="orders-empty">
                  <Package size="48" class="mx-auto text-stone-200" />
                  <p class="text-stone-500">No order history found for this member.</p>
                  <button @click="setPage('menu')" class="text-amber-900 font-bold text-sm">Order your first cup today!</button>
                </div>

                <div v-else class="space-y-4" id="orders-list">
                  <div 
                    v-for="order in memberOrders" 
                    :key="order.id"
                    class="bg-white rounded-2xl border border-stone-200 shadow-sm overflow-hidden"
                    id="order-card"
                  >
                    <!-- Order Summary -->
                    <div class="p-6 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 border-b border-stone-50">
                      <div class="flex items-center bg-stone-50 p-2 rounded-xl">
                        <Calendar size="20" class="text-amber-900 mr-3" />
                        <div>
                          <div class="text-[10px] font-bold text-stone-400 uppercase tracking-widest leading-none mb-1">Date</div>
                          <div class="font-bold text-stone-900 text-sm">{{ formatDate(order.order_date) }}</div>
                        </div>
                      </div>
                      
                      <div class="flex-1">
                        <div class="text-[10px] font-bold text-stone-400 uppercase tracking-widest leading-none mb-1">Store</div>
                        <div v-if="order.store_location" class="text-sm font-medium text-stone-700">
                          {{ order.store_location.city }}, {{ order.store_location.state }}
                          <span v-if="order.store_location.address" class="block text-xs text-stone-500">{{ order.store_location.address }}</span>
                        </div>
                        <div v-else class="text-sm font-medium text-stone-700">Uncle Joe's Coffee House</div>
                      </div>

                      <div class="flex items-center gap-6">
                        <div class="text-right">
                          <div class="text-[10px] font-bold text-stone-400 uppercase tracking-widest leading-none mb-1">Total</div>
                          <div class="font-extrabold text-amber-950">{{ formatPrice(order.total_amount || order.order_total) }}</div>
                        </div>
                        <div class="px-3 py-1 bg-amber-50 rounded-lg text-amber-900 text-xs font-bold border border-amber-100">
                          +{{ order.points_earned || 0 }} pts
                        </div>
                      </div>
                    </div>

                    <!-- Line Items -->
                    <div class="bg-stone-50/30 p-4 sm:p-6 space-y-3" id="order-items-list">
                      <div class="text-[10px] font-bold text-stone-400 uppercase tracking-widest mb-2">Order Details</div>
                      <div 
                        v-for="item in order.items" 
                        :key="item.id || item.item_name"
                        class="flex justify-between items-center text-sm p-2 hover:bg-white rounded-lg transition-colors"
                        id="order-line-item"
                      >
                        <div class="flex items-center space-x-3">
                          <div class="w-8 h-8 bg-stone-100 rounded-lg flex items-center justify-center text-amber-900">
                            <Coffee size="16" />
                          </div>
                          <div>
                            <div class="font-bold text-stone-900">{{ item.item_name }}</div>
                            <div class="text-[10px] text-stone-500">{{ item.size || 'Standard' }}</div>
                          </div>
                        </div>
                        <div class="flex items-center space-x-8">
                          <div class="text-stone-400 text-xs text-right">
                            {{ item.quantity }} x {{ formatPrice(item.price) }}
                          </div>
                          <div class="font-bold text-stone-800 w-16 text-right">
                            {{ formatPrice(item.quantity * item.price) }}
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- LOCATIONS PAGE -->
      <div v-else-if="currentPage === 'locations'" class="space-y-8 animate-in fade-in duration-500" id="page-locations">
        <header class="text-center space-y-4">
          <h2 class="text-4xl font-extrabold text-amber-900 uppercase tracking-tighter">Our Locations</h2>
          <p class="text-stone-500 max-w-xl mx-auto">Visit us at any of our warm and welcoming regional coffee houses.</p>
        </header>

        <!-- Location Filters -->
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-stone-200 space-y-6">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="relative flex-1 md:col-span-2">
              <Search class="absolute left-3 top-1/2 -translate-y-1/2 text-stone-400" size="18" />
              <input 
                v-model="locationSearch"
                type="text" 
                placeholder="Search by city, state, or address..." 
                class="w-full pl-10 pr-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none transition-all"
                id="location-search-input"
              />
            </div>
            <select 
              v-model="locationState"
              class="px-4 py-3 bg-stone-50 border border-stone-200 rounded-xl focus:ring-2 focus:ring-amber-500 outline-none"
              id="location-state-select"
            >
              <option value="All">All States</option>
              <option v-for="state in locationStates" :key="state" :value="state">{{ state }}</option>
            </select>
          </div>
          
          <div class="flex flex-wrap items-center justify-between gap-4 border-t pt-4">
            <label class="flex items-center space-x-3 cursor-pointer group">
              <div class="relative">
                <input type="checkbox" v-model="locationOpenOnly" class="sr-only" />
                <div 
                  class="w-11 h-6 rounded-full shadow-inner transition-all duration-300" 
                  :class="locationOpenOnly ? 'bg-green-600' : 'bg-stone-300'"
                ></div>
                <div 
                  class="absolute left-1 top-1 bg-white w-4 h-4 rounded-full shadow-md transition-all duration-300" 
                  :class="{'translate-x-5': locationOpenOnly}"
                ></div>
              </div>
              <span 
                class="text-sm font-bold transition-all duration-300"
                :class="locationOpenOnly ? 'text-green-700 underline decoration-green-200' : 'text-stone-600'"
              >
                Only show open stores
              </span>
            </label>
            
            <div class="text-sm text-stone-500">
              Showing {{ filteredLocations.length }} matching stores
            </div>
          </div>
        </div>

        <!-- Locations List -->
        <div v-if="isLoadingLocations" class="py-20 flex flex-col items-center justify-center text-stone-400 space-y-4" id="locations-loading">
          <Loader2 class="animate-spin" size="48" />
          <p class="font-medium">Finding nearby shops...</p>
        </div>

        <div v-else-if="locationError" class="py-20 bg-red-50 border border-red-100 rounded-2xl flex flex-col items-center justify-center text-red-700 space-y-4" id="locations-error">
          <AlertCircle size="48" />
          <p class="font-bold text-lg">Oops! {{ locationError }}</p>
          <button @click="fetchLocations" class="px-6 py-2 bg-red-600 text-white rounded-lg font-medium shadow-sm hover:bg-red-700">Try Again</button>
        </div>

        <div v-else-if="filteredLocations.length === 0" class="py-20 text-center space-y-4" id="locations-empty">
          <p class="text-2xl font-bold text-stone-400">No stores found matching your criteria.</p>
          <button @click="locationSearch = ''; locationState = 'All'; locationOpenOnly = false" class="px-6 py-2 bg-stone-200 text-stone-700 rounded-lg hover:bg-stone-300 transition-colors">Reset Selection</button>
        </div>

        <div v-else class="space-y-6" id="locations-items">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div 
              v-for="loc in visibleLocations" 
              :key="loc.id"
              class="bg-white rounded-2xl border border-stone-200 shadow-sm overflow-hidden flex flex-col group hover:border-amber-900 transition-all duration-300"
              id="location-card"
            >
              <div class="p-6 flex-1 space-y-6">
                <!-- Header -->
                <div class="flex justify-between items-start">
                  <div class="space-y-1">
                    <h4 class="text-xl font-extrabold text-stone-900 group-hover:text-amber-900 transition-colors">{{ loc.city }} House</h4>
                    <p class="text-sm font-medium text-amber-700 uppercase tracking-widest">{{ loc.state }}</p>
                  </div>
                  <div 
                    v-if="!loc.open_for_business" 
                    class="px-3 py-1 bg-stone-100 text-stone-500 text-[10px] font-bold rounded-full border border-stone-200"
                    id="status-closed"
                  >
                    Not currently open
                  </div>
                  <div 
                    v-else 
                    class="px-3 py-1 bg-green-50 text-green-700 text-[10px] font-bold rounded-full border border-green-100 animate-pulse"
                    id="status-open"
                  >
                    Open for business
                  </div>
                </div>

                <!-- Contact & Info -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-sm">
                  <div class="space-y-3">
                    <div class="flex items-start text-stone-600">
                      <MapPin class="mr-2 mt-0.5 shrink-0 text-amber-900" size="16" />
                      <span class="leading-tight">{{ getAddress(loc) }}</span>
                    </div>
                    <div v-if="loc.phone_number" class="flex items-center text-stone-600">
                      <Phone class="mr-2 shrink-0 text-amber-900" size="16" />
                      <span>{{ loc.phone_number }}</span>
                    </div>
                    <div v-if="loc.near_by" class="p-3 bg-stone-50 rounded-lg border border-stone-100 italic text-stone-500 text-xs">
                      "{{ loc.near_by }}"
                    </div>
                  </div>
                  
                  <div class="space-y-3">
                    <div class="flex items-center text-stone-900 font-bold mb-1">
                      <Clock class="mr-2 text-amber-900" size="16" />
                      <span>Store Hours</span>
                    </div>
                    <div class="space-y-1 text-xs text-stone-600">
                      <div class="flex justify-between">
                        <span class="font-medium text-amber-900">Today</span>
                        <span>{{ loc.open_for_business ? getTodayHours(loc) : 'Store hours not available' }}</span>
                      </div>
                      <div class="h-px bg-stone-100 my-1"></div>
                      <div v-if="loc.open_for_business" class="grid grid-cols-2 gap-x-4 gap-y-1 text-[10px]">
                        <div class="flex justify-between"><span>Mon</span> <span>{{ formatHours(loc.hours_monday_open, loc.hours_monday_close) }}</span></div>
                        <div class="flex justify-between"><span>Tue</span> <span>{{ formatHours(loc.hours_tuesday_open, loc.hours_tuesday_close) }}</span></div>
                        <div class="flex justify-between"><span>Wed</span> <span>{{ formatHours(loc.hours_wednesday_open, loc.hours_wednesday_close) }}</span></div>
                        <div class="flex justify-between"><span>Thu</span> <span>{{ formatHours(loc.hours_thursday_open, loc.hours_thursday_close) }}</span></div>
                        <div class="flex justify-between"><span>Fri</span> <span>{{ formatHours(loc.hours_friday_open, loc.hours_friday_close) }}</span></div>
                        <div class="flex justify-between"><span>Sat</span> <span>{{ formatHours(loc.hours_saturday_open, loc.hours_saturday_close) }}</span></div>
                        <div class="flex justify-between"><span>Sun</span> <span>{{ formatHours(loc.hours_sunday_open, loc.hours_sunday_close) }}</span></div>
                      </div>
                      <div v-else class="text-stone-400 italic">
                        Check back later for updated hours.
                      </div>
                    </div>
                  </div>
                </div>

                <!-- Amenity Badges -->
                <div class="flex flex-wrap gap-2 pt-2 border-t border-stone-50">
                  <div v-if="loc.wifi" class="flex items-center px-2 py-1 bg-stone-100 text-stone-700 rounded-md text-[10px] font-medium" id="amenity-wifi">
                    <Wifi size="12" class="mr-1" /> Wi-Fi
                  </div>
                  <div v-if="loc.drive_thru" class="flex items-center px-2 py-1 bg-stone-100 text-stone-700 rounded-md text-[10px] font-medium" id="amenity-drivethru">
                    <Truck size="12" class="mr-1" /> Drive-Thru
                  </div>
                  <div v-if="loc.door_dash" class="flex items-center px-2 py-1 bg-stone-100 text-stone-700 rounded-md text-[10px] font-medium" id="amenity-doordash">
                    <Package size="12" class="mr-1" /> DoorDash
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Show More -->
          <div v-if="filteredLocations.length > locationsVisibleCount" class="flex justify-center pt-8">
            <button 
              @click="showMoreLocations"
              class="px-10 py-4 bg-white border-2 border-amber-900 text-amber-900 font-bold rounded-xl hover:bg-amber-900 hover:text-white transition-all shadow-lg active:scale-95"
              id="btn-show-more"
            >
              Show More Locations
            </button>
          </div>
        </div>
      </div>

    </main>

    <!-- Footer -->
    <footer class="bg-amber-950 text-white py-12 border-t border-amber-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 text-center md:text-left">
          <div class="space-y-4">
            <div class="flex items-center justify-center md:justify-start">
              <div class="p-2 bg-white rounded-lg text-amber-950 mr-3">
                <Coffee size="20" />
              </div>
              <span class="font-bold text-lg uppercase tracking-widest">Uncle Joe's</span>
            </div>
            <p class="text-amber-200/60 text-sm italic">"Brewing happiness in every cup since 1994."</p>
          </div>
          
          <div class="space-y-4">
            <h5 class="text-sm font-bold uppercase tracking-widest text-amber-400">Quick Navigation</h5>
            <div class="flex flex-col space-y-2 text-sm text-stone-300">
              <a href="#" @click.prevent="setPage('home')" class="hover:text-white transition-colors">Home</a>
              <a href="#" @click.prevent="setPage('menu')" class="hover:text-white transition-colors">Browse Menu</a>
              <a href="#" @click.prevent="setPage('locations')" class="hover:text-white transition-colors">Store Locations</a>
            </div>
          </div>
          
          <div class="space-y-4">
            <h5 class="text-sm font-bold uppercase tracking-widest text-amber-400">Stay Connected</h5>
            <p class="text-stone-300 text-sm">Join our newsletter for coffee tips and exclusive news.</p>
            <div class="flex max-w-xs mx-auto md:mx-0">
              <input type="email" placeholder="Email Address" class="flex-1 bg-white/10 border border-white/20 rounded-l-lg px-4 py-2 text-sm outline-none focus:ring-1 focus:ring-amber-500" />
              <button class="bg-amber-600 px-4 py-2 rounded-r-lg text-sm font-bold hover:bg-amber-500 transition-colors">Join</button>
            </div>
          </div>
        </div>
        
        <div class="mt-12 pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center text-[10px] text-stone-500 font-medium uppercase tracking-widest gap-4">
          <p>&copy; 2024 Uncle Joe's Coffee Company. All Rights Reserved.</p>
          <div class="flex space-x-6">
            <a href="#" class="hover:text-stone-300 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-stone-300 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>
  </div>

  <!-- Cart Sidebar Overlay -->
  <aside 
    v-if="isCartOpen" 
    class="fixed inset-0 z-[100] flex justify-end"
    id="cart-overlay"
  >
    <div class="absolute inset-0 bg-stone-900/40 backdrop-blur-sm" @click="isCartOpen = false"></div>
    <div class="relative w-full max-w-md bg-white h-full shadow-2xl flex flex-col animate-in slide-in-from-right duration-300">
      <div class="p-6 border-b border-stone-100 flex justify-between items-center bg-stone-50">
        <div class="flex items-center text-amber-900">
          <ShoppingCart class="mr-3" size="24" />
          <h2 class="text-xl font-extrabold uppercase tracking-tight">Your Cart</h2>
        </div>
        <button @click="isCartOpen = false" class="p-2 hover:bg-stone-200 rounded-full transition-colors text-stone-500">
          <X size="24" />
        </button>
      </div>

      <div class="flex-1 overflow-y-auto p-6 space-y-6">
        <div v-if="cartItems.length === 0" class="h-full flex flex-col items-center justify-center text-center space-y-4 text-stone-400">
          <ShoppingCart size="64" stroke-width="1" />
          <div>
            <p class="text-lg font-bold text-stone-600">Your cart is empty</p>
            <p class="text-sm">Add some delicious coffee to get started!</p>
          </div>
          <button @click="isCartOpen = false; setPage('menu')" class="px-6 py-2 bg-amber-900 text-white rounded-lg font-bold text-sm">Browse Menu</button>
        </div>

        <div v-else class="space-y-4">
          <div 
            v-for="item in cartItems" 
            :key="item.id"
            class="flex items-center justify-between p-4 bg-stone-50 rounded-2xl border border-stone-100 group"
          >
            <div class="flex items-center space-x-4">
              <div class="w-10 h-10 bg-amber-100 rounded-xl flex items-center justify-center text-amber-900">
                <Coffee size="20" />
              </div>
              <div class="space-y-0.5">
                <div class="font-bold text-stone-900 leading-tight">{{ item.name }}</div>
                <div class="text-[10px] text-stone-500 uppercase tracking-widest font-medium">{{ item.size }}</div>
                <div class="text-xs font-bold text-amber-700">{{ formatPrice(item.price) }}</div>
              </div>
            </div>

            <div class="flex items-center space-x-3">
              <div class="flex items-center bg-white border border-stone-200 rounded-lg overflow-hidden h-8">
                <button @click="decreaseCartQuantity(item.id)" class="px-2 hover:bg-stone-100 text-stone-500"><Minus size="12" /></button>
                <span class="px-2 text-xs font-bold">{{ item.quantity }}</span>
                <button @click="addToCart(item)" class="px-2 hover:bg-stone-100 text-stone-500"><Plus size="12" /></button>
              </div>
              <button @click="removeFromCart(item.id)" class="p-2 text-stone-300 hover:text-red-500 transition-colors">
                <Trash2 size="16" />
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Cart Footer -->
      <div v-if="cartItems.length > 0" class="p-6 bg-stone-50 border-t border-stone-200 space-y-4">
        <div class="space-y-2 text-sm">
          <div class="flex justify-between text-stone-500">
            <span>Subtotal</span>
            <span class="font-medium text-stone-900">{{ formatPrice(cartSubtotal) }}</span>
          </div>
          <div class="flex justify-between text-stone-500">
            <span>Estimated Sales Tax (7%)</span>
            <span class="font-medium text-stone-900">{{ formatPrice(cartTax) }}</span>
          </div>
          <div class="pt-2 border-t border-stone-200 flex justify-between items-center">
            <span class="text-lg font-bold text-stone-900 uppercase tracking-tighter">Total</span>
            <span class="text-2xl font-extrabold text-amber-950">{{ formatPrice(cartTotal) }}</span>
          </div>
        </div>

        <button 
          @click="isCheckoutPreviewOpen = true; isCartOpen = false"
          class="w-full py-4 bg-amber-900 text-white font-extrabold rounded-xl shadow-lg hover:bg-amber-800 transition-all active:scale-95 text-lg uppercase tracking-widest"
        >
          Checkout Preview
        </button>
        <button @click="clearCart" class="w-full text-stone-400 text-xs font-bold uppercase tracking-widest hover:text-red-600 transition-colors">Clear Cart</button>
      </div>
    </div>
  </aside>

  <!-- Checkout Preview Modal -->
  <div v-if="isCheckoutPreviewOpen" class="fixed inset-0 z-[110] flex items-center justify-center p-4">
    <div class="absolute inset-0 bg-stone-900/60 backdrop-blur-md" @click="isCheckoutPreviewOpen = false"></div>
    <div class="relative w-full max-w-lg bg-white rounded-3xl shadow-2xl overflow-hidden animate-in zoom-in-95 duration-200">
      <div class="p-8 text-center space-y-6">
        <div class="w-20 h-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto shadow-inner">
          <CreditCard size="40" />
        </div>
        
        <div class="space-y-2">
          <h2 class="text-3xl font-extrabold text-amber-900">Checkout Preview Complete</h2>
          <p class="text-stone-500 italic">"Your order looks perfect! Just one more step."</p>
        </div>

        <div class="bg-stone-50 rounded-2xl p-6 border border-stone-100 space-y-4 text-left">
          <div class="text-xs font-bold text-stone-400 uppercase tracking-widest mb-2 border-b pb-2">Order Summary</div>
          <div class="space-y-2 max-h-40 overflow-y-auto">
            <div v-for="item in cartItems" :key="item.id" class="flex justify-between items-center text-sm">
              <span class="text-stone-700">{{ item.quantity }}x {{ item.name }} ({{ item.size }})</span>
              <span class="font-bold text-stone-900">{{ formatPrice(item.price * item.quantity) }}</span>
            </div>
          </div>
          <div class="pt-2 border-t border-stone-200 space-y-1">
            <div class="flex justify-between text-xs text-stone-500">
              <span>Subtotal</span>
              <span>{{ formatPrice(cartSubtotal) }}</span>
            </div>
            <div class="flex justify-between text-xs text-stone-500">
              <span>Estimated Tax</span>
              <span>{{ formatPrice(cartTax) }}</span>
            </div>
            <div class="flex justify-between text-lg font-extrabold text-amber-950 pt-1">
              <span>Total Amount</span>
              <span>{{ formatPrice(cartTotal) }}</span>
            </div>
          </div>
        </div>

        <div class="p-4 bg-amber-50 rounded-xl border border-amber-100 text-amber-900 text-sm font-medium">
          Note: This is a preview. Payment happens at the store when you pick up your order.
        </div>

        <div class="flex flex-col sm:flex-row gap-3">
          <button 
            @click="clearCart(); isCheckoutPreviewOpen = false"
            class="flex-1 py-4 bg-amber-900 text-white font-extrabold rounded-xl shadow-lg hover:bg-amber-800 transition-all active:scale-95 uppercase tracking-widest"
          >
            Finish & Clear Cart
          </button>
          <button 
            @click="isCheckoutPreviewOpen = false"
            class="flex-1 py-4 bg-stone-100 text-stone-600 font-extrabold rounded-xl hover:bg-stone-200 transition-all uppercase tracking-widest"
          >
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations using Tailwind-like syntax but baked in */
.animate-in {
  animation: animate-in 0.5s ease-out forwards;
}

@keyframes animate-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.fade-in {
  animation: fade-in 0.5s ease-out forwards;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f1f1f1;
}
::-webkit-scrollbar-thumb {
  background: #78350f; /* amber-900 */
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #451a03; /* amber-950 */
}
</style>
