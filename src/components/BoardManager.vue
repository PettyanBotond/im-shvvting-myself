<script setup>
import { deleteGames, getGames, postGames } from '../Board';
</script>

<script>
    export default {
        data() {
            return {
                games: [],
                newGames: {
                    title: "",
                    category: "",
                    image: "",
                    isAvailable:"",
                },
            };
        },
        methods: {
            async loadGames() {
                this.games = await getGames();
            },
            async postGame() {
                await postGames(this.newGames);
                await this.loadGames();
            },
            async deleteGame() {
                await deleteGames(this.newGames.id);
                await this.loadGames();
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
        </thead>
        <tbody>
            <tr v-for="game in games">
                <td>{{ game.id }}</td>
                <td>{{ game.title }}</td>
                <td>{{ game.category }}</td>
                <td>.<img :src="game.image" :alt="game.name"></td>
                <td>{{ game.isAvailable }}</td>
                <td><button @click="deleteGame()">Delete</button></td>
            </tr>
        </tbody>
    </table>
    <form v-on:submit.prevent="postGame">
        <label for="title"></label>
        <input v-model="this.newGames.title" type="" name="title">
        
        <label for="category"></label>
        <input v-model="this.newGames.category" type="" name="category">

        <label for="image"></label>
        <input v-model="this.newGames.image" type="" name="image">
        
        <label for="isAvailable"></label>
        <input v-model="this.newGames.isAvailable" type="" name="isAvailable">
        
        <button type="submit" @click="postGame">Submit</button>
    </form>
</template>