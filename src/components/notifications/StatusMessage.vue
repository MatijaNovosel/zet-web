<template>
  <div
    v-if="message"
    class="alerts d-flex flex-column align-center"
  >
    <v-alert
      class="py-1 px-6 unselectable elevation-5"
      density="compact"
      rounded="lg"
      color="white"
      width="fit-content"
    >
      <span class="text-subtitle-1 message">
        {{ message }}
      </span>
    </v-alert>
  </div>
</template>

<script setup lang="ts">
import client from "@/plugins/axios";
import { onMounted, ref } from "vue";

const message = ref<string | null>(null);

onMounted(async () => {
  try {
    const { data } = await client.get("/status_message");
    message.value = data?.message ?? null;
  } catch {
    message.value = null;
  }
});
</script>

<style scoped lang="scss">
.alerts {
  position: fixed;
  top: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: max-content;
  max-width: calc(100vw - 20px);
  text-align: center;
  z-index: 1000000001;
}

.message {
  white-space: pre-line;
}
</style>
