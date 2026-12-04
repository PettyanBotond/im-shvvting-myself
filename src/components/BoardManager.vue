<script setup>

</script>
<script>
    export default {
        data() {
            return {
                games: [],
                newGames: {
                    title="i",
                    category="",
                    image="",
                    isAvailable=""
                }
            };
        },
        methods: {
            async loadGames() {
                this.games = await getGames();
            },
            async postGame() {
                this.games = await postGames();
            },
            async deleteGame() {
                this.games = await deleteGames();
            },
        },
        mounted() {
            this.loadGames();
        },
        computed() {
            
        },
    }
</script>

<template>
    <table>
        <thead>
            <tr>
                <th>Id</th>
                <th>Title</th>
                <th>Category</th>
                <th>Image</th>
                <th>Available</th>
            </tr>
            <tbody>
                <tr v-for="game in games">
                    <td>{{ game.id }}</td>
                    <td>{{ game.title }}</td>
                    <td>{{ game.category }}</td>
                    <td>.<img :src="game.image" :alt="game.name"></td>
                    <td>{{ game.isAvailable }}</td>
                </tr>
            </tbody>
        </thead>
    </table>
    <form>
        <label for="title"></label>
        <input v-model="this.newGames.title" type="" name="title">
        
        <label for="category"></label>
        <input v-model="this.newGames.category" type="" name="category">

        <label for="image"></label>
        <input v-model="this.newGames.image" type="" name="image">
        
        <label for="isAvailable"></label>
        <input v-model="this.newGames.isAvailable" type="" name="isAvailable">
    </form>
</template>