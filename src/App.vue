<template>
  <div id="app">
    <h1>This is my second Vue assignment</h1>
    <input v-model="modalTheme" placeholder="Enter theme (sales/default)" />
    <button @click="openModal">Open Modal</button>
    <ModalCreate v-if="showModal" :title="modalTitle" :content="modalContent" :theme="modalTheme" @close="closeModal">
      <template v-slot:default>
        <p>This is additional content passed via default slot.</p>
      </template>
      <template v-slot:links>
        <a href="#" class="link-button">Link 1</a>
        <a href="#" class="link-button">Link 2</a>
      </template>
    </ModalCreate>
  </div>
</template>

<script>
import ModalCreate from './components/ModalCreate.vue';


export default {
  name: 'App',
  components: {
    ModalCreate,
  },
  data() {
    return {
      showModal: false,
      modalTitle: 'Sign up for the Giveaway!',
      modalContent: 'Grab your ninja swag for half price!',
      modalTheme: 'sales',
    };
  },
  methods: {
    openModal() {
      this.showModal = true;
    },
    closeModal() {
      this.showModal = false;
    },
  },
};
</script>

<style scoped>
#app {
  text-align: center;
  padding: 20px;
}

h1 {
  margin-top: 0;
  font-size: clamp(1.3rem, 4vw, 3rem);
  font-weight: 800;
  color: #8B0000;
  text-shadow: 2px 2px 8px rgba(139, 0, 0, 0.4);
  letter-spacing: 2px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

input {
  margin: 10px;
  padding: 8px 12px;
  font-size: 1rem;
  border: 2px solid #d8a1a1;
  border-radius: 6px;
  transition: border-color 0.3s ease;
  width: 100%;
  max-width: 300px;
  box-sizing: border-box;
}

input:focus {
  outline: none;
  border-color: #CD5C5C;
  box-shadow: 0 0 5px rgba(205, 92, 92, 0.5);
}

button {
  margin: 10px;
  padding: 10px 20px;
  font-size: 1rem;
  border: none;
  border-radius: 6px;
  background-color: #CD5C5C;
  color: white;
  cursor: pointer;
  transition: background-color 0.3s ease;
  max-width: 320px;
}

button:hover {
  background-color: #B24E4E;
}

button:active {
  background-color: #8B3B3B;
}

button:disabled {
  background-color: #aaa;
  cursor: not-allowed;
}
</style>