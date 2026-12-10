<script setup>
import { supabase } from '../supabase'

defineProps({
    username: {
        type: String,
        default: 'PLAYER 1'
    }
})

const handleLogout = async () => {
    await supabase.auth.signOut()
}
</script>

<template>
    <nav
        class="sticky top-0 z-50 w-full bg-console-panel border-b-2 border-console-border shadow-[0_4px_0px_0px_#000000] px-6 py-3 mb-8">
        <div class="flex justify-between items-center w-full">
            <!-- Sisi Kiri: Logo & Nama Game -->
            <div class="flex items-center gap-3">
                <svg class="w-9 h-9 drop-shadow-[2px_2px_0px_rgba(0,0,0,0.8)]" viewBox="0 0 16 16"
                    shape-rendering="crispEdges">
                    <path fill="#1e293b" d="M3 1h10v1h1v1h1v10h-1v1h-1v1H3v-1H2v-1H1V3h1V2h1V1z" />
                    <path fill="#0f172a" d="M3 2h10v1h1v10h-1v1H3v-1H2V3h1V2z" />
                    <path fill="#ffffff" d="M3 4h6v2H8V5H7v6h1v1H4v-1h1V5H4v1H3V4z" />
                    <path fill="#22c55e" d="M12 5h1v1h1v1h-1v1h-1v1h-1v1h-1v1H9v-1H8V9H7V8h1V7h1v1h1V7h1V6h1V5z" />
                    <path fill="#86efac" d="M12 6h1v1h-1V6zm-1 1h1v1h-1V7zm-1 1h1v1h-1V8z" />
                </svg>
                <span class="font-pixel text-2xl text-arcade-orange tracking-wider">TUNTAS</span>
            </div>

            <!-- Sisi Kanan: Status Player & Tombol Exit -->
            <div class="flex items-center gap-4">
                <span class="font-pixel text-xs text-arcade-yellow hidden sm:inline">
                    P1: {{ username.toUpperCase() }}
                </span>
                <button @click="handleLogout"
                    class="font-pixel text-[10px] bg-arcade-red hover:bg-rose-600 text-white px-3 py-1.5 border-2 border-black rounded-none shadow-[3px_3px_0px_0px_#000000] active:translate-x-[2px] active:translate-y-[2px] active:shadow-none transition cursor-pointer">
                    EXIT
                </button>
            </div>
        </div>
    </nav>
</template>
