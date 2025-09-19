<script setup lang="ts">

import { RouterLink } from 'vue-router'
</script>

<template>
  <header>
    <div class="logo-wrapper flex-box align-items justify-content-center">
      <img alt="Vue logo" class="logo" src="@/assets/logo.svg" />
    </div>
    <div class="menu-wrapper">
      <div class="container">
        <ul>
          <li>
            <RouterLink to="/">Home</RouterLink>
          </li>
          <li>
            <RouterLink to="/filter">Filter</RouterLink>
          </li>
        </ul>
      </div>

    </div>



    <div class="wrapper">
<!--      <HelloWorld msg="You did it!" />-->

      <nav>

      </nav>
    </div>
  </header>
</template>

<style scoped>
.logo-wrapper {
  height: 142px;

  .logo {
    width: 216px;
    height: auto;
  }

  @media only screen and (max-width: 767px) {
    height: 82px;

    .logo {
      width: 120px;
    }
  }


}

.menu-wrapper {
  background-color: #004682;

  ul {
    margin-bottom: 0;

    li {
      display: inline-block;


      a {
        text-decoration: none;
        display: block;
        padding: 20px;

        color: #FFF;

        &:hover {
          text-decoration: underline;
          background-color: #00315c;
        }

        &.router-link-active {
          background-color: #fff;
          color: #004682;
        }
      }

    }
  }
}
</style>