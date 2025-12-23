<script lang="ts">
  export let margin = true;
</script>

<div class="relative">
  <!-- Page shadow and border -->
  <div class="absolute inset-0 bg-gray-50 dark:bg-gray-800 rounded-lg shadow-sm -m-4"></div>
  
  <!-- Page margin background -->
  {#if margin}
    <div class="absolute inset-0 bg-white dark:bg-gray-900 rounded-lg -m-2"></div>
  {/if}
  
  <!-- Main page content area -->
  <div class="relative bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-700 rounded-lg shadow-inner min-h-[500px] p-8 my-4 mx-auto max-w-4xl">
    <!-- Page header area (optional) -->
    <div class="border-b border-gray-100 dark:border-gray-800 pb-4 mb-4">
      <slot name="header"></slot>
    </div>
    
    <!-- Main content slot -->
    <div class="min-h-[400px]">
      <slot></slot>
    </div>
    
    <!-- Page footer area (optional) -->
    <div class="border-t border-gray-100 dark:border-gray-800 pt-4 mt-4">
      <slot name="footer"></slot>
    </div>
  </div>
  
  <!-- Page number indicator -->
  <div class="text-center text-gray-400 dark:text-gray-500 text-sm mt-2">
    Page 1
  </div>
</div>
