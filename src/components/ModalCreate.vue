<template>
  <div class="modal-backdrop" @click="handleBackdropClick">
    <div class="modal" :class="{ 'sales-theme': theme === 'sales' }">
      <h2 class="modal-title">{{ title }}</h2>
      <div class="modal-content">
        <slot></slot>
        <p>{{ content }}</p>
      </div>
      <div class="modal-links">
        <slot name="links"></slot>
      </div>
      <button @click="$emit('close')">Close</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ModalCreate',
  props: {
    title: {
      type: String,
      required: true,
    },
    content: {
      type: String,
      required: true,
    },
    theme: {
      type: String,
      default: 'default',
    },
  },
  methods: {
    handleBackdropClick(event) {
      if (event.target.classList.contains('modal-backdrop')) {
        this.$emit('close');
      }
    },
  },
};
</script>

<style scoped>
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(139, 135, 135, 0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}
.modal {
  background: #0d3661;
  padding: 20px;
  border-radius: 8px;
  width: 450px;
  max-width: 80%;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.modal-title {
  margin: 0 0 10px;
  color: #ffd0d0;
}
.modal-content {
  margin-bottom: 20px;
  color: #ffeeee;
}
.modal-links {
  margin-bottom: 20px;
}
.link-button {
  display: inline-block;
  padding: 8px 16px;
  margin: 0 5px;
  background: #007bff;
  color: white;
  text-decoration: none;
  border-radius: 4px;
}
.link-button:hover {
  background: #0056b3;
}
.sales-theme {
  background: #d23b3b !important;
}
.sales-theme .modal-title {
  color: #fbf9f9 !important;
  font-weight: bold;
}
.sales-theme .modal-content {
  color: #e1dede !important;
}
.sales-theme .link-button {
  color: #d23b3b !important;
  background: #f9f7f6 !important;
}
.sales-theme .link-button:hover {
  background: #e03a00 !important;
}
button {
  padding: 8px 16px;
  cursor: pointer;
  background: #ccc;
  border: none;
  border-radius: 4px;
}
button:hover {
  background: #bbb;
}
</style>