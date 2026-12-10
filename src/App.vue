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
    }
  })
})
</script>

<template>
  <Auth v-if="!session" />

  <div v-else class="min-h-screen bg-console-bg flex flex-col">
    <Navbar :username="session.user.user_metadata?.display_name || session.user.email.split('@')[0]"
      @logout="handleLogout" />

    <div class="crt-scanlines inset-0 z-50 pointer-events-none bg-console-panel w-full max-w-md rounded-2xl p-6 mx-4 items-center self-center">
      <div class="flex items-center justify-between mb-6">
        <div>
          <h1 class="text-xl font-bold text-arcade-orange">Welcome to your gaming console,</h1>
          <div
            class="inline-block bg-slate-950/80 border-2 border-slate-700 px-3 py-1 mt-1 shadow-[2px_2px_0px_#000000]">
            <p class="text-lg text-cyan-400 tracking-wider">
              {{ session.user.user_metadata?.display_name || session.user.email.split('@')[0] }}
            </p>
          </div>
        </div>
      </div>

      <form @submit.prevent="addTask" class="flex gap-2 mb-6">
        <input v-model="newTask" type="text" placeholder="+ input a new quest..."
          class="flex-1 px-4 py-2 bg-slate-950 text-arcade-green placeholder:text-slate-500 border-2 border-console-border rounded-none focus:outline-none focus:border-arcade-yellow" />
        <button type="submit"
          class="bg-arcade-orange hover:bg-orange-500 text-slate-950 font-pixel text-xs font-bold px-4 py-2 rounded-none border-2 border-black shadow-[3px_3px_0px_0px_#000000] active:translate-x-[2px] ative:translate-y-[2px] active:shadow-none transition cursor-pointer">
          Tambah
        </button>
      </form>

      <!-- Indikator Loading -->
      <div v-if="isLoading" class="font-pixel text-center text-arcade-yellow py-6 text-xs animate-pulse">
        LOADING QUESTS...
      </div>

      <ul v-else-if="tasks.length > 0" class="space-y-3">
        <li v-for="task in tasks" :key="task.id"
          class="flex items-center justify-between p-3 bg-slate-950/80 border-2 border-console-border rounded-none shadow-[3px_3px_0px_0px_#000000] transition">
          <div class="flex items-center gap-3">
            <!-- Checkbox Kustom Bergaya Pixel -->
            <input type="checkbox" :checked="task.is_completed" @change="toggleTask(task)"
              class="appearance-none w-5 h-5 border-2 border-console-border bg-slate-900 checked:bg-arcade-green checked:border-arcade-green rounded-none cursor-pointer relative shrink-0 after:content-['✓'] after:hidden checked:after:block after:text-slate-950 after:font-bold after:text-xs after:text-center after:leading-4" />

            <!-- Judul Tugas -->
            <span :class="task.is_completed ? 'line-through text-slate-500' : 'text-slate-100 font-medium'">
              {{ task.title }}
            </span>
          </div>

          <div class="flex items-center gap-2 shrink-0">
            <!-- Badge Status Selesai -->
            <span v-if="task.is_completed"
              class="font-pixel text-[10px] text-arcade-green border border-arcade-green px-1.5 py-0.5">
              CLEAR
            </span>

            <!-- Tombol Hapus Bergaya Arcade -->
            <button @click="deleteTask(task.id)"
              class="font-pixel text-[10px] bg-arcade-red hover:bg-rose-600 text-white px-2 py-1 border-2 border-black rounded-none shadow-[2px_2px_0px_0px_#000000] active:translate-x-[1px] active:translate-y-[1px] active:shadow-none transition cursor-pointer">
              DEL
            </button>
          </div>
        </li>
      </ul>

      <!-- Pesan jika daftar kosong -->
      <p v-else class="text-center text-slate-400 py-6 text-sm">
        NO ACTIVE QUESTS. INPUT ONE ABOVE!
      </p>


    </div>
  </div>
</template>