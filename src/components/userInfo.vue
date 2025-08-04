<template>
    <div class="user-info">
        <h2>User Information</h2>
        <div class="info">
            <p><strong>Name : </strong>{{ name }}</p>
            <p><strong>Address : </strong>{{ address }}</p>
            <p><strong>Date of Birth : </strong>{{ dob }}</p>
        </div>

        <div class="buttons">
            <button @click="calculateAge">Calculate Age</button>
            <button @click="validateAge" class="validate">Validate Age</button>
        </div>

        <p v-if="age !== null" class="age-result"><strong>Age ::</strong> {{ age }}</p>

        <p v-if="ageValidated && age < 18" class="error">You are Under age.😀😀😀</p>
        <p v-if="agaValidated !== null && age >= 18" class="success">
            You are ok to use the website.
        </p>
    </div>
</template>

<script>
export default {
    data() {
        return {
            name: "kanha",
            address: 'bihar',
            dob: '200-04-09',
            age: null,
            agaValidated: true

        }
    },
    methods: {
        calculateAge() {
            const birthDate = new Date(this.dob);
            const today = new Date();
            let age = today.getFullYear() - birthDate.getFullYear();
            const m = today.getMonth() - birthDate.getMonth();
            if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) {
                age--;
            }
            this.age = age;
        },
        validateAge() {
            this.calculateAge();
            this.ageValidated = true;
        }
    }
}
</script>

<style scoped>
.user-info {
    background: #fff;
    padding: 1.5rem;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.05);
    margin-bottom: 2rem;
}

h2 {
    color: rgb(111, 121, 118);
    margin: 0;
    text-align: center;
    font-family: 'Courier New', Courier, monospace;
}

.info p {
    margin: 5px 0;
    color: rgb(162, 160, 36);
}

.button {
    margin-top: 1rem;
}

button {
    background-color: rgb(79, 107, 131);
    border: none;
    color: #fff;
    padding: 0.3rem 1rem;
    font-size: 14px;
    border-radius: 5px;
    cursor: pointer;
    margin-right: 0.5rem;
    transition: background-color 0.3s;
}

button:hover {
    background-color: rgb(50, 81, 107);
}

.validate {
    background-color: rgb(76, 187, 150);
}

.validate:hover {
    background-color: rgb(26, 188, 134);
}

.age-result {
    margin-top: 10px;
    font-weight: bold;
}

.error {
    color: red;
    margin-top: 10px;
}

.success {
    color: green;
    margin-top: 10px;
}
</style>