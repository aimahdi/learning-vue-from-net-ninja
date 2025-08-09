<template>

    <form @submit.prevent="handleSubmit">

        <label>Email:</label>
        <input type="email" required v-model="email">
        <p class="formError">{{ emailError }}</p>
        <label>Password:</label>
        <input type="password" required v-model="password">
        <p class="formError">{{ passwordError }}</p>

        <label>Role: </label>

        <select v-model="role">
            <option value="select">-Select-</option>
            <option value="developer">Web Developer</option>
            <option value="designer">Web Designer</option>
        </select>

        <p class="formError">{{ roleError }}</p>

        <label>Skills</label>
        <input type="text" v-model="tempSkill" @keydown="addSkill">
        <p class="formError">{{ skillError }}</p>

        <div v-for="skill in skills" :key="skill" class="pill">
            {{ skill }} <span @click="removeSkill(skill)">x</span>
        </div>

        <div class="terms">
            <input type="checkbox" v-model="terms" required>
            <label>Accept terms and conditions</label>
        </div>


        <div class="submit">
            <button>Create an account</button>
        </div>


    </form>


</template>

<script>

export default {
    data() {
        return {
            email: 'test@mail.com',
            emailError: '',
            password: '',
            passwordError: '',
            role: 'select',
            roleError: '',
            terms: false,
            tempSkill: '',
            skillError: '',
            skills: []

        }
    },
    methods: {

        addSkill(e) {
            if (e.key === 'Enter') {
                e.preventDefault()



                if (this.tempSkill) {

                    if (!this.skills.includes(this.tempSkill)) {
                        this.skills.push(this.tempSkill)
                    }
                    this.tempSkill = ''
                }
            }
        },

        removeSkill(skillToRemove) {
            this.skills = this.skills.filter(skill => skill !== skillToRemove)
        },
        handleSubmit() {
            const emailRegex = /^(([^<>()[\]\\.,;:\s@"]+(\.[^<>()[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
            // Fixed: Proper password regex (minimum 8 characters, at least one letter and one number)
            const passwordRegex = /^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d@$!%*#?&]{8,}$/

            let isValid = true

            if (!emailRegex.test(this.email.toString())) {
                this.emailError = 'Please enter a valid email address'
                isValid = false // Fixed: boolean instead of string
            } else {
                this.emailError = ''
            }

            if (!passwordRegex.test(this.password.toString())) {
                this.passwordError = 'Password must be at least 8 characters with letters and numbers'
                isValid = false // Fixed: boolean instead of string
            } else {
                this.passwordError = ''
            }

            if (this.role === 'select') {
                this.roleError = 'Please select a role'
                isValid = 'false'
            } else {
                this.roleError = ''
            }



            if (this.skills.length === 0) {

                this.skillError = 'Please select at least one skill'
                isValid = 'false'
            } else {
                this.skillError = ''
            }

            const submitData = {
                'email': this.email,
                'password': this.password,
                'role': this.role,
                'skills': this.skills,
                'terms': this.terms
            }

            if (isValid === true) console.log('Form submitted successfully, ', submitData)



        }

    }

}

</script>

<style>
form {
    max-width: 420px;
    margin: 30px auto;
    background: white;
    text-align: left;
    padding: 40px;
    border-radius: 10px;
}

label {
    color: #aaa;
    display: inline-block;
    margin: 25px 0 15px;
    font-size: 0.6em;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: bold;
}

input,
select {
    display: block;
    padding: 10px 6px;
    width: 100%;
    box-sizing: border-box;
    border: none;
    border-bottom: 1px solid #ddd;
    color: #555;
}

input[type='checkbox'] {
    display: inline-block;
    width: 16px;
    margin: 0 10px 0 0;
    position: relative;
    top: 2px;
}

.pill {
    display: inline-block;
    margin: 20px 10px 0 0;
    padding: 6px 12px;
    background: #eee;
    border-radius: 20px;
    font-size: 12px;
    letter-spacing: 1px;
    font-weight: bold;
    color: #777;


}

.pill span {
    background-color: #555;
    padding: 0 4px;
    color: white;
    cursor: pointer;
}

.formError {
    color: red;
    font-size: 12px;
    margin: 5px 0 0;
}

button {
    background: #0b6dff;
    border: 0;
    padding: 10px 20px;
    margin-top: 20px;
    color: white;
    border-radius: 20px;
}

.submit {
    text-align: center;
}
</style>