<style>
h1 {
  color: blue;
}
</style>
<template>
  <div>
    <h1>Selamat Datang di Nuxt JS</h1>
    <p>Belajar Nuxt untuk Mahasiswa</p>

    <NuxtLink to="/">Home</NuxtLink>
    <NuxtLink to="/about">About</NuxtLink>
    <template>
      <button @click="klik">Klik Saya</button>
    </template>
  </div>
</template>
<script setup>
function klik() {
  alert("Tombol diklik");
}
</script>
