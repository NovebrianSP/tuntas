<script setup>
import { ref, onMounted } from 'vue'
import { supabase } from './supabase'

const newTask = ref('')
const tasks = ref([])
const isLoading = ref(true)

// 1. READ: Mengambil semua data tugas dari Supabase saat halaman dibuka
const fetchTasks = async () => {
  isLoading.value = true
  const { data, error } = await supabase
    .from('tasks')
    .select('*')
    .order('created_at', { ascending: false }) // Tugas terbaru muncul di paling atas

  if (error) {
    console.error('Gagal mengambil data:', error.message)
  } else {
    tasks.value = data
  }
  isLoading.value = false
}

// 2. CREATE: Menambah tugas baru ke Supabase
const addTask = async () => {
  if (newTask.value.trim() === '') return

  const { data, error } = await supabase
    .from('tasks')
    .insert([{ title: newTask.value }])
    .select() // Mengembalikan data yang baru saja disimpan beserta ID aslinya

  if (error) {
    console.error('Gagal menambah tugas:', error.message)
  } else if (data) {
    tasks.value.unshift(data[0]) // Tambahkan ke urutan paling atas di layar
    newTask.value = ''
  }
}

// 3. UPDATE: Mengubah status selesai di Supabase
const toggleTask = async (task) => {
  const newStatus = !task.is_completed

  const { error } = await supabase
    .from('tasks')
    .update({ is_completed: newStatus })
    .eq('id', task.id) // Cari baris dengan ID yang sesuai

  if (error) {
    console.error('Gagal memperbarui status:', error.message)
  } else {
    task.is_completed = newStatus // Perbarui tampilan di layar
  }
}

// 4. DELETE: Menghapus tugas dari Supabase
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

// Jalankan fetchTasks otomatis begitu komponen dimuat
onMounted(() => {
  fetchTasks()
})
</script>

<template>
  <div class="min-h-screen bg-slate-100 flex items-center justify-center p-4">
    <div class="bg-white w-full max-w-md rounded-2xl shadow-lg p-6">
      
      <!-- Header -->
      <div class="mb-6">
        <h1 class="text-2xl font-bold text-slate-800">Tuntas ✅</h1>
        <p class="text-sm text-slate-500">Kelola tugas harianmu dengan fokus.</p>
      </div>

      <!-- Form Tambah Tugas -->
      <form @submit.prevent="addTask" class="flex gap-2 mb-6">
        <input 
          v-model="newTask"
          type="text" 
          placeholder="Tulis tugas baru..." 
          class="flex-1 px-4 py-2 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500 text-slate-700"
        />
        <button 
          type="submit" 
          class="bg-blue-600 hover:bg-blue-700 text-white font-medium px-4 py-2 rounded-lg transition cursor-pointer"
        >
          Tambah
        </button>
      </form>

      <!-- Indikator Loading -->
      <div v-if="isLoading" class="text-center text-slate-400 py-6 text-sm">
        Memuat daftar tugas...
      </div>

      <!-- Daftar Tugas -->
      <ul v-else-if="tasks.length > 0" class="space-y-3">
        <li 
          v-for="task in tasks" 
          :key="task.id"
          class="flex items-center justify-between p-3 bg-slate-50 rounded-lg border border-slate-200"
        >
          <div class="flex items-center gap-3">
            <input 
              type="checkbox" 
              :checked="task.is_completed"
              @change="toggleTask(task)"
              class="w-5 h-5 text-blue-600 rounded focus:ring-blue-500 cursor-pointer"
            />
            <span 
              :class="task.is_completed ? 'line-through text-slate-400' : 'text-slate-700 font-medium'"
            >
              {{ task.title }}
            </span>
          </div>

          <button 
            @click="deleteTask(task.id)"
            class="text-red-500 hover:text-red-700 text-sm font-medium px-2 py-1 rounded hover:bg-red-50 transition cursor-pointer"
          >
            Hapus
          </button>
        </li>
      </ul>

      <!-- Pesan jika daftar kosong -->
      <p v-else class="text-center text-slate-400 py-6 text-sm">
        Belum ada tugas. Yuk tambah satu!
      </p>

    </div>
  </div>
</template>