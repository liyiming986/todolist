<script setup>
import { ref } from 'vue'

const str = ref("");

const list = ref([
  {
    name: "做作业",
    done: false
  },

]);

function add(){
  list.value.push({
   name: str.value,
   done: false
  });
  str.value = ""; 
}
function del(index){
  list.value.splice(index,1);
}
function done(index){
  list.value[index].done = !list.value[index].done;
}
</script>

<template>
  <div class="baiban">
    <div class="title">李仪明的待做事</div>

    <div class="todofrom">
      <input v-model="str"
      type="text" 
      class="todoinput" 
      placeholder="add a todo">
      </input>
      <div @click="add" class="todobutton">Add Todo</div>
    </div>

    <div v-for="(item,index) in list" :class="[item.done? 'item complete':'item']">
      <div>
        <input @click="done(index)" type="checkbox" />
        <span class="name">{{ item.name }}</span>
      </div>

      <div @click="del(index)" class="del">del</div>
    </div>
  </div>
</template>

<style scoped>

  :global(body) {
    background: linear-gradient(
      to right, 
      rgb(113,65,168), 
      rgb(44,114,251));
  }
  .baiban{
    width: 98%;
    height: 500px;
    margin-top: 30px;
    margin-left: 1%;
    border-radius: 20px;
    background-color: #fff;

    padding: 20px;
    box-sizing: border-box;
  }
  .title{
    text-align: center;
    font-size: 30px;
    font-weight: 700;  
  }
  .todofrom{
    display: flex;
    margin: 30px;
  }
  .todoinput{
    padding-left: 15px;
    border-radius: 20px 0 0 20px;
    width: 60%;
    height: 50px;
    border: 1px solid #D3D3D3;
    outline: none;
  }
  .todobutton{ 
    width: 100px;
    height:53px;
    text-align: center;
    color:#ffff;
    line-height: 53px;
    background: linear-gradient(
      to right,
      rgb(113, 65, 168),
      rgb(44,114,251,1)
    );
    border-radius: 0 20px 20px 0;
    cursor: pointer;
    user-select: none;
  }
  .item{
    display: flex;

    align-items: center;
    justify-content: space-between;

    box-sizing: border-box;
    width: 80%;
    height: 50px;
    margin: 8px auto;
    padding: 16px;
    border-radius: 20px 20px 20px 20px;
    box-shadow: rgba(149,157,165,0.2) 0 8px 20px;

    user-select: none;
  }
  .del{
    color:red;
    user-select: none;
  }
  .complete{
    text-decoration: line-through;
    opacity: 0.4;

  }
       
</style>
