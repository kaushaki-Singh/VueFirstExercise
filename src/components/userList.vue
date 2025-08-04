<template>
    <div class="user-list">
        <h2>User List</h2>
        <div class="user-card" v-for="(user, index) in users" :key="index">
            <img :src="user.imageUrl" alt="User Image">
            <div class="details">
                <p><strong>Username:</strong> {{ user.Name }}</p>
                <p><strong>Age:</strong> {{ user.Age }}</p>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            users: [
                {
                    Name: "koku",
                    Age: 24,
                    imageUrl:"https://static.vecteezy.com/system/resources/thumbnails/026/189/701/small_2x/little-chicken-cartoon-animation-ai-generated-photo.jpg"
                },
                {
                    Name: "kiku",
                    Age: 10,
                    imageUrl:"https://tse2.mm.bing.net/th/id/OIP.udcUCDaoje0LY62aYu74JgHaHa?pid=Api&P=0&h=180",
                },
            ]
        }
    }
}
</script>

<style scoped>
.user-list {
    background: #fff;
    padding: 1rem;
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.05);
}

h2 {
    color: aquamarine;
    font-size: 1.6rem;
    text-align: center;
    font-family: 'Courier New', Courier, monospace;
}

h2,
p {
    color: rgb(24, 64, 122);
    margin: 0
}

.user-card {
    display: flex;
    align-items: center;
    gap: 15px;
    padding: 10px 0;
    border-bottom: 1px solid #eee;
}

.user-card:last-child {
    border-bottom: none;
}

.user-card img {
    width: 100px;
    height: 100px;
    object-fit: cover;
    border-radius: 6px;
}

.details p {
    margin: 5px 0
}
</style>
