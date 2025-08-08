<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Capacitor Plugins</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="ion-padding" style="height: 500px;">
      
       
          <img :src="imageURL" alt="" /> 
      
      
      <button @click="makePhoto">Take Photo</button>
    </ion-content>

  </ion-page>
</template>

<script lang="ts" setup>
import {Camera, CameraResultType} from '@capacitor/camera'
import {ref} from 'vue'

const imageURL = ref('')
const makePhoto = async () =>{
  const image = await Camera.getPhoto({
    quality: 80,
    allowEditing: true,
    resultType: CameraResultType.Uri
  }
    
  )
  imageURL.value =image.webPath || ''
  console.log("imageURL", typeof imageURL.value)
}
</script>

<style scoped>
</style>