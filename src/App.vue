<template>
  <div>
    <form v-on:submit.prevent="doLogin">
      <div>
        <label for="username">id: </label>
        <input type="text" id="username" v-model="username">
      </div>
      <div>
        <label for="password">pw :</label>
        <input type="password" id="password" v-model="password">
      </div>
      <div>
        <button>login</button>
      </div>
    </form>
  </div>
</template>

<script>
import axios from 'axios';
export default {
  data: function() {
    return {
      username : '',
      password : '',
    }
  },
  computed : {
    validatedUsername: function() {
      if(this.username.length < 0) {
        return null
      }
      return this.username
    },
    validatedPassword: function() {
      if(this.password.length < 0) {
        return null
      }
      return this.password
    }
  },
  methods : {
    doLogin: async function () {
      // event.preventDefault();
      console.log(this.validatedUsername);
      console.log(this.validatedPassword);
      const url = "https://jsonplaceholder.typicode.com/users" 
      let data = {
        'username': this.username,
        'password': this.password
      };
      let res = await axios.post(url, data)
      .then(res => {
        console.log("axios res => ", res.data)
        return res.data
      })
      .catch(e => {
        console.log("error res => ", e)
      })

      console.log('test~~ =>', res);
      
    }
  }
}
</script>

<style>
form {
  width: 300px;
}
div {
  display: flex;
  flex-basis: content;
}
label {
  width: 50px;
}
</style>