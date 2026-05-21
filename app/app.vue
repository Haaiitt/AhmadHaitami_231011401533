<!-- <template>
  <div>
    <NuxtLayout />
    <Header />
    <NuxtPage />
  </div>
</template> -->

<template>
  <div>
    <table border="1">
      <thead>
        <td>Nama</td>
        <td>Harga</td>
        <td>Stock</td>
        <td>Deskripsi</td>
      </thead>
      <tbody>
        <template v-for="category in data" :key="category.id">
          <tr v-for="product in category.products" :key="product.id">
            <td>{{ product.name }}</td>
            <td>{{ product.price }}</td>
            <td>{{ product.stock }}</td>
            <td>{{ category.name }}</td>
          </tr>
        </template>
      </tbody>
    </table>
  </div>
</template>

<script setup>
const { data } = await useFetch("http://localhost:8080/categories");
</script>
