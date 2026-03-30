<template>
  <div>
    <div>
      <h3> </h3>
      <label>Title</label>
      <input type="text" v-model="title1">
      <label>Price :</label>
      <input type="number" v-model="price1">
      <label>Count :</label>
      <input type="number" v-model="count1">
    </div>

    <div>
      <h3>Product 2:</h3>
      <label>Title</label>
      <input type="text" v-model="title2">
      <label>Price :</label>
      <input type="number" v-model="price2">
      <label>Count :</label>
      <input type="number" v-model="count2">
    </div>

    <div>
      <h3>Product 3:</h3>
      <label>Title</label>
      <input type="text" v-model="title3">
       <label>Price :</label>
      <input type="number" v-model="price3">
       <label>Price :</label>
      <input type="number" v-model="count3">
    </div>

    <div><label> Total :{{ total }}</label></div>
    <div><label> Tax :{{ tax }}</label></div>
  </div>
</template>

<script>
    export default {
        name:'ChekNote',
        data() {
            return {
                title1:'',
                price1: 0,
                count1: 0,

                title2:'',
                price2: 0,
                count2: 0,

                title3:'',
                price3: 0,
                count3: 0,
            }
        },
      computed: {
        total() {
           return this.price1 * this.count1 + this.price2 * this.count2 + this.price3 * this.count3
        },
        tax(){
            return this.total*0.2
        }
      },
    }
</script>

<style lang="scss" scoped>

</style>