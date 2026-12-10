<script setup>
import { ref, onMounted } from 'vue'
import { supabase } from './supabase'
import Auth from './components/Auth.vue'
import Navbar from './components/Navbar.vue'

const session = ref(null)
const newTask = ref('')
const tasks = ref([])
const isLoading = ref(true)

const fetchTasks = async () => {
  isLoading.value = true
  const { data, error } = await supabase
    .from('tasks')
    .select('*')
    .order('created_at', { ascending: false })

  if (error) {
    console.error('Gagal mengambil data:', error.message)
  } else {
    tasks.value = data
  }
  isLoading.value = false
}

const addTask = async () => {
  if (newTask.value.trim() === '') return

  const { data, error } = await supabase
    .from('tasks')
    .insert([{ title: newTask.value }])
    .select()

  if (error) {
    console.error('Gagal menambah tugas:', error.message)
  } else if (data) {
    tasks.value.unshift(data[0])
    newTask.value = ''
  }
}

const toggleTask = async (task) => {
  const newStatus = !task.is_completed

  const { error } = await supabase
    .from('tasks')
    .update({ is_completed: newStatus })
    .eq('id', task.id)

  if (error) {
    console.error('Gagal memperbarui status:', error.message)
  } else {
    task.is_completed = newStatus
  }
}

const deleteTask = async (id) => {
  const { error } = await supabase
    .from('tasks')
    .delete()
    .eq('id', id)

  if (error) {
    console.error('Gagal menghapus tugas:', error.message)
  } else {
    tasks.value = tasks.value.filter(task => task.id !== id)
  }
}

onMounted(() => {
  supabase.auth.getSession().then(({ data }) => {
    session.value = data.session
    if (session.value) fetchTasks()
  })

  supabase.auth.onAuthStateChange((_event, _session) => {
    session.value = _session
    if (_session) {
      fetchTasks()
    } else {
      tasks.value = []
    }
  })
})
</script>

<template>
  <Auth v-if="!session" />

  <div v-else class="min-h-screen bg-console-bg flex flex-col items-center pb-12">
    <Navbar :username="session.user.user_metadata?.display_name || session.user.email.split('@')[0]" />

    <!-- 1. Casing Luar Monitor PC Tabung -->
    <div class="bg-crt-casing border-4 border-crt-bezel shadow-[10px_10px_0px_0px_#000000] w-full max-w-md rounded-xl p-4 sm:p-5 mx-4">
      
      <!-- 2. Layar Kaca Gelap Cekung di Dalam Monitor -->
      <div class="bg-console-panel border-4 border-slate-900 rounded-lg p-5 shadow-[inset_0_0_24px_rgba(0,0,0,0.85)] relative overflow-hidden">
        
        <!-- 3. Lapisan Efek CRT Terpisah (Aman Diklik) -->
        <div class="crt-scanlines absolute inset-0 z-10 pointer-events-none"></div>

        <!-- Header Sapaan Player -->
        <div class="mb-6 relative z-20">
          <h1 class="text-lg font-bold text-arcade-orange leading-snug">
            Welcome to your gaming console,
          </h1>
          <div class="inline-block bg-slate-950/80 border-2 border-slate-700 px-3 py-1 mt-2 shadow-[2px_2px_0px_#000000]">
            <p class="font-pixel text-sm text-cyan-400 tracking-wider">
              {{ session.user.user_metadata?.display_name || session.user.email.split('@')[0] }}
            </p>
          </div>
        </div>

        <!-- Form Tambah Tugas -->
        <form @submit.prevent="addTask" class="flex gap-2 mb-6 relative z-20">
          <input 
            v-model="newTask" 
            type="text" 
            placeholder="+ input a new quest..."
            class="flex-1 min-w-0 px-3 py-2 bg-slate-950 text-arcade-green placeholder:text-slate-500 border-2 border-console-border rounded-none focus:outline-none focus:border-arcade-yellow text-sm" 
          />
          <button 
            type="submit"
            class="bg-arcade-orange hover:bg-orange-500 text-slate-950 font-pixel text-xs font-bold px-4 py-2 rounded-none border-2 border-black shadow-[3px_3px_0px_0px_#000000] active:translate-x-[2px] active:translate-y-[2px] active:shadow-none transition cursor-pointer shrink-0"
          >
            Tambah
          </button>
        </form>

        <!-- Indikator Loading -->
        <div v-if="isLoading" class="font-pixel text-center text-arcade-yellow py-6 text-xs animate-pulse relative z-20">
          LOADING QUESTS...
        </div>

        <!-- Daftar Tugas -->
        <ul v-else-if="tasks.length > 0" class="space-y-3 relative z-20">
          <li 
            v-for="task in tasks" 
            :key="task.id"
            class="flex items-center justify-between gap-2 p-3 bg-slate-950/80 border-2 border-console-border rounded-none shadow-[3px_3px_0px_0px_#000000] transition"
          >
            <div class="flex items-center gap-3 min-w-0">
              <!-- Checkbox Kustom Bergaya Pixel -->
              <input 
                type="checkbox" 
                :checked="task.is_completed" 
                @change="toggleTask(task)"
                class="appearance-none w-5 h-5 border-2 border-console-border bg-slate-900 checked:bg-arcade-green checked:border-arcade-green rounded-none cursor-pointer relative shrink-0 after:content-['✓'] after:hidden checked:after:block after:text-slate-950 after:font-bold after:text-xs after:text-center after:leading-4" 
              />

              <!-- Judul Tugas -->
              <span 
                :class="task.is_completed ? 'line-through text-slate-500' : 'text-slate-100 font-medium'"
                class="break-words text-sm"
              >
                {{ task.title }}
              </span>
            </div>

            <div class="flex items-center gap-2 shrink-0">
              <!-- Badge Status Selesai -->
              <span 
                v-if="task.is_completed"
                class="font-pixel text-[10px] text-arcade-green border border-arcade-green px-1.5 py-0.5"
              >
                CLEAR
              </span>

              <!-- Tombol Hapus Bergaya Arcade -->
              <button 
                @click="deleteTask(task.id)"
                class="font-pixel text-[10px] bg-arcade-red hover:bg-rose-600 text-white px-2 py-1 border-2 border-black rounded-none shadow-[2px_2px_0px_0px_#000000] active:translate-x-[1px] active:translate-y-[1px] active:shadow-none transition cursor-pointer"
              >
                DEL
              </button>
            </div>
          </li>
        </ul>

        <!-- Pesan jika daftar kosong -->
        <p v-else class="text-center text-slate-400 py-6 text-sm relative z-20">
          NO ACTIVE QUESTS. INPUT ONE ABOVE!
        </p>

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