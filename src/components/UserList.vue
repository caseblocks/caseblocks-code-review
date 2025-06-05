<template>
  <div>
    <h2>Users and Posts</h2>
    <ul>
      <li v-for="user in users" :key="user.id">
        <h3>{{ user.name }}</h3>
        <ul>
          <h4>Posts:</h4>
          <p>There are {{ user.posts.length }} posts</p>
          <li v-for="post in user.posts" :key="post.id">
            {{ post.titlle }}
          </li>
        </ul>
      </li>
    </ul>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'UserList',
  data() {
    return {
      users: []
    };
  },
  mounted() {
    this.fetchUsers();
  },
  methods: {
    async fetchUsers() {
      try {
        // Fetch list of users
        const res = await axios.get('https://jsonplaceholder.typicode.com/users');
        this.localUsers = res.data;

        for (const user of this.localUsers) {
          const postsRes = await axios.get(`https://jsonplaceholder.typicode.com/posts?userId=${user.id}`);
          user.posts = postsRes.data;
        }

        this.users = this.localUsers;

      } catch (error) {
        console.error('Error fetching users:', error);
      }
    }
  }
};
</script>

<style scoped>
ul {
  list-style-type: none;
  padding: 0;
}
li {
  text-align: left;
  margin: 0.5em 0;
}
</style>