<script setup>
import { ref } from 'vue'
import { supabase } from '../supabase'

const username = ref('')
const email = ref('')
const password = ref('')
const isLoading = ref(false)
const isRegisterMode = ref(false)
const message = ref('')

const handleAuth = async () => {
  isLoading.value = true
  message.value = ''

  if (isRegisterMode.value) {
    const { error } = await supabase.auth.signUp({
      email: email.value,
      password: password.value,
      options: {
        data: {
          display_name: username.value
        }
      }
    })
    
    if (error) {
      message.value = 'ERROR: ' + error.message
    } else {
      message.value = 'PLAYER REGISTERED! SILAKAN MASUK.'
      isRegisterMode.value = false
      username.value = ''
    }
  } else {
    const { error } = await supabase.auth.signInWithPassword({
      email: email.value,
      password: password.value
    })
    if (error) {
      message.value = 'ACCESS DENIED: ' + error.message
    }
  }

  isLoading.value = false
}
</script>

<template>
  <div class="min-h-screen bg-console-bg flex items-center justify-center p-4">
    
    <!-- 1. Casing Luar Monitor PC Tabung -->
    <div class="bg-crt-casing border-4 border-crt-bezel shadow-[10px_10px_0px_0px_#000000] w-full max-w-md rounded-xl p-4 sm:p-5 mx-4">
      
      <!-- 2. Layar Kaca Gelap Cekung di Dalam Monitor -->
      <div class="bg-console-panel border-4 border-slate-900 rounded-lg p-5 shadow-[inset_0_0_24px_rgba(0,0,0,0.85)] relative overflow-hidden">
        
        <!-- 3. Lapisan Efek CRT Terpisah (Aman Diklik) -->
        <div class="crt-scanlines absolute inset-0 z-10 pointer-events-none"></div>

        <!-- Header Start Screen -->
        <div class="mb-6 text-center relative z-20">
          <h1 class="font-pixel text-2xl text-arcade-orange tracking-widest">TUNTAS</h1>
          <p class="font-pixel text-[10px] text-arcade-yellow mt-2">
            {{ isRegisterMode ? '[ CREATE NEW PLAYER ]' : '[ PRESS START TO LOGIN ]' }}
          </p>
        </div>

        <form @submit.prevent="handleAuth" class="space-y-4 relative z-20">
          <!-- Input Username (Mode Daftar) -->
          <div v-if="isRegisterMode">
            <label class="font-pixel block text-[10px] text-slate-300 mb-1.5">PLAYER NAME</label>
            <input 
              v-model="username"
              type="text" 
              required
              placeholder="Contoh: Novebrian"
              class="w-full px-3 py-2 bg-slate-950 text-arcade-green placeholder:text-slate-600 border-2 border-console-border rounded-none focus:outline-none focus:border-arcade-yellow text-sm"
            />
          </div>

          <!-- Input Email -->
          <div>
            <label class="font-pixel block text-[10px] text-slate-300 mb-1.5">EMAIL</label>
            <input 
              v-model="email"
              type="email" 
              required
              placeholder="player@email.com"
              class="w-full px-3 py-2 bg-slate-950 text-arcade-green placeholder:text-slate-600 border-2 border-console-border rounded-none focus:outline-none focus:border-arcade-yellow text-sm"
            />
          </div>

          <!-- Input Kata Sandi -->
          <div>
            <label class="font-pixel block text-[10px] text-slate-300 mb-1.5">PASSWORD</label>
            <input 
              v-model="password"
              type="password" 
              required
              minlength="6"
              placeholder="Minimal 6 karakter"
              class="w-full px-3 py-2 bg-slate-950 text-arcade-green placeholder:text-slate-600 border-2 border-console-border rounded-none focus:outline-none focus:border-arcade-yellow text-sm"
            />
          </div>

          <!-- Pesan Status / Error -->
          <p v-if="message" class="font-pixel text-[10px] text-center text-arcade-yellow leading-relaxed">
            {{ message }}
          </p>

          <!-- Tombol Submit Arcade -->
          <button 
            type="submit" 
            :disabled="isLoading"
            class="w-full font-pixel text-xs bg-arcade-orange hover:bg-orange-500 text-slate-950 font-bold py-3 border-2 border-black rounded-none shadow-[4px_4px_0px_0px_#000000] active:translate-x-[2px] active:translate-y-[2px] active:shadow-none transition cursor-pointer disabled:opacity-50 mt-2"
          >
            {{ isLoading ? 'LOADING...' : (isRegisterMode ? 'REGISTER' : 'START GAME') }}
          </button>
        </form>

        <!-- Tombol Ganti Mode Login/Register -->
        <div class="mt-6 text-center border-t border-slate-700 pt-4 relative z-20">
          <button 
            @click="isRegisterMode = !isRegisterMode; message = ''"
            class="text-xs text-slate-300 hover:text-arcade-yellow underline cursor-pointer"
          >
            {{ isRegisterMode ? 'Sudah punya akun? Masuk di sini' : 'Belum punya akun? Buat Player baru' }}
          </button>
        </div>

      </div>

      <!-- 4. Bagian Bawah Monitor (Ventilasi, Logo Merek & Lampu Power) -->
      <div class="flex items-center justify-between mt-3 px-1">
        <div class="flex items-center gap-2">
          <div class="flex gap-1">
            <span class="w-1 h-2.5 bg-crt-bezel"></span>
            <span class="w-1 h-2.5 bg-crt-bezel"></span>
            <span class="w-1 h-2.5 bg-crt-bezel"></span>
          </div>
          <span class="font-pixel text-[9px] text-slate-600 tracking-widest">TUNTAS-CRT 98</span>
        </div>

        <div class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-arcade-green shadow-[0_0_8px_#4ADE80] animate-pulse"></span>
          <div class="w-5 h-3.5 bg-slate-500 border-b-2 border-r-2 border-slate-700 rounded-xs"></div>
        </div>
      </div>

    </div>
  </div>
</template>