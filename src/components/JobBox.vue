<template>
  <div class="job">
    <div class="job-date">
      <slot name="date"></slot>
    </div>
    <div class="job-key-infos">
      <div class="job-title">
        <slot name="title"></slot>
      </div>
      <div class="job-company">
        <slot name="company"></slot>
      </div>
    </div>
    <div class="job-tasks">
      <slot name="tasks"></slot>
    </div>
  </div>
</template>

<script>
export default {}
</script>
