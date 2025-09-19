<script setup lang="ts">

import { RouterLink } from 'vue-router'
</script>

<template>
  <footer>
    <div class="container">
      <div class="flex-box">
        <div class="footer-menu-wrapper">
          <ul>
            <li>
              <RouterLink to="/">Home</RouterLink>
            </li>
            <li>
              <RouterLink to="/filter">Filter</RouterLink>
            </li>
          </ul>
        </div>
        <div class="logo-wrapper">
          <img alt="Vue logo" class="logo" src="@/assets/logo-white.svg" />
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
  footer {
    padding: 2rem 0;
    background-color: #004682;

    ul li a {
      text-decoration: none;
      color: #FFF;
      line-height: 1.8;

      &:hover {
        text-decoration: underline;
      }
    }

    .logo  {
      width: 120px;
    }
  }
</style>