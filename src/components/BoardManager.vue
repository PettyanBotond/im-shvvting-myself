<script setup>
import { deleteGames, postGames, getGames } from '../Board';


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
                this.games = await postGames(this.newGame);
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
                <th>ID</th>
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
                    <td><button @click="deleteGames">Delete</button></td>
                </tr>
            </tbody>
        </thead>
    </table>
    <form v-on:submit.prevent="createGames()">
        <label for="title"></label>
        <input v-model="this.newGames.title" type="" name="title">
        
        <label for="category"></label>
        <input v-model="this.newGames.category" type="" name="category">

        <label for="image"></label>
        <input v-model="this.newGames.image" type="" name="image">
        
        <label for="isAvailable"></label>
        <input v-model="this.newGames.isAvailable" type="" name="isAvailable">
        
        <button type="submit">Submit</button>
    </form>
</template>