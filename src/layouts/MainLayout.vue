<template class="body">
  <div>
   <div class="flex-container">
   <q-layout view="lHh Lpr lFf" class="bg-primary">
       <q-img
       src= "treelan.png"
       class="bg absolute"
     />
     <q-page-container>
       <router-view />
     </q-page-container>
   </q-layout>
   </div>
  </div>
</template>
<style>
.bg{
  width:100%;
  max-width:100%;
  height:100%;
}
 body {
  overflow-x: hidden;
  overflow-y: hidden;
}
</style>
