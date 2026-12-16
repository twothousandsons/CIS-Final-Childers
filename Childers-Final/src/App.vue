<template>
  

  <div v-if="!isLoggedIn" class="container">
    <h2> Login Box</h2>
    <br>
    <form @submit.prevent="login"> 

        <div> 
          <label> Password: </label>
          <input type="password" v-model="password" placeholder="Enter your password" required/>

        </div>

      <button type="submit"> Login </button>
    </form>
    <p v-if="errorMessage" class="error"> {{ errorMessage }}</p>
  </div>

  <div v-if="isLoggedIn" class="container success">

    <h2> Login Successful</h2>
    <p> You have successfully logged in</p>
    <h2> Books </h2>
    <ul>
      <li v-for="(book, index) in books" :key="index">
        {{ book.title }} - Year-> {{ book.year }} 
      </li>
    </ul>

  </div>
  
 
</template>

<script>

export default {
  name: 'App',

  data(){
    return{
       books : [],
       password: '',
       isLoggedIn: false,
       errorMessage:''

    }
  },
  methods: {


     async login(){
          const res= await fetch("https://cis255.vercel.app/api",{

            method: 'POST',
            headers:{
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({ password: this.password })

          });

          // console.log(res);
          if(res.ok){
            
            const data = await res.json();
            this.books = data.books;
            console.log(this.books);

            this.isLoggedIn= true; 
            this.errorMessage='';
          }else{
            const error = await res.json()
            this.errorMessage = error.message || 'Login failed. Please try again.';
          }



     }
    
  }

}
</script>
<style>
/* Import Google Font */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300&display=swap');

/* Reset default browser styles */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* Set body font */
body {
  font-family: 'Montserrat', sans-serif;
}

/* Container for login form and success message */
.container {
  display:flex;
  justify-content: center;
  flex-direction: column;   
  align-items: center;
  max-width: 400px;           /* Maximum width */
  margin: 30px auto;          /* Center horizontally with top margin */
  overflow: auto;             /* Handle overflow content */
  min-height: 300px;          /* Minimum height */
  border: 0.3em solid black;  /* Black border */
  padding: 30px;              /* Internal spacing */
  border-radius: 5px;         /* Rounded corners */
}

/* Spacing for divs */
div {
  margin-bottom: 0.5em;
}

/* Style for input fields */
input {
  width: 100%;                /* Full width */
  padding: 10px;              /* Internal spacing */
  margin: 10px 0;             /* Top and bottom margin */
  border: 1px solid #ddd;     /* Light gray border */
  border-radius: 4px;         /* Slightly rounded corners */
}

/* Style for buttons */
button {
  width: 100%;                /* Full width */
  padding: 10px;              /* Internal spacing */
  background-color: #4CAF50;  /* Green background */
  color: white;               /* White text */
  border: none;               /* No border */
  border-radius: 4px;         /* Slightly rounded corners */
  cursor: pointer;            /* Show pointer cursor on hover */
  font-size: 16px;            /* Font size */
}

/* Button hover effect */
button:hover {
  background-color: #45a049;  /* Darker green on hover */
}

/* Error message styling */
.error {
  color: red;                 /* Red text for errors */
  margin-top: 10px;           /* Space above error message */
}

/* Success message styling */
.success {
  display:grid;
  grid-template-columns: 200 px 200 px 200px;
  grid-template-rows: auto auto auto;
  
  background-color: #d4edda;  /* Light green background */
  border-color: #28a745;      /* Green border */
  color: #155724;             /* Dark green text */
  text-align: center;         /* Center text */
  
}

/* Success heading styling */
.success h2 {
  color: #28a745;             /* Green color for checkmark and heading */
  margin-bottom: 15px;        /* Space below heading */
}
</style>