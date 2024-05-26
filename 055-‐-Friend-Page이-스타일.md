## Friend 페이지
```javascript
<template>
  <div class="friend-list">
    <h2>Friends</h2>
    <FriendCard v-for="(item, index) in friends" 
      :key="index" 
      :friend="item" 
      :country="countryCode[item.contryCode]"
      @deleteFriend="deleteFriend(index)" 
    />
    <div class="add-friend-form">
      <input v-model="newFriend.name" placeholder="Enter friend's name">
      <input v-model="newFriend.age" placeholder="Enter friend's age" type="number">
      <select v-model="newFriend.contryCode">
        <option v-for="(name, code) in countryCode" :key="code" :value="code">{{ name }}</option>
      </select>
      <button @click="addFriend">Add Friend</button>
    </div>
  </div>
</template>
```
![image](https://github.com/leeyeoninha/inProg/assets/153468902/128e3c74-e5ff-45c6-94a7-2616e5fc29cc)

```javascript
<style scoped>
.friend-list {
  text-align: center;
  max-width: 600px;
  margin: auto;
  padding: 20px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.add-friend-form input, .add-friend-form select, .add-friend-form button {
  margin: 10px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.add-friend-form button {
  background-color: #4CAF50;
  color: white;
  cursor: pointer;
}
</style>
```
![image](https://github.com/leeyeoninha/inProg/assets/153468902/d4ab9527-01c8-4008-ad9f-57a4f3cd1e05)


## FriendCard 페이지

```javascript
<template>
  <div class="friendCard">
    <p class="txtBlock">{{ friend.name }}는 {{ country }} 출신이며 {{ friend.age }}살입니다.</p>
    <button @click="$emit('deleteFriend')">Delete</button>
  </div>
</template>
```
![image](https://github.com/leeyeoninha/inProg/assets/153468902/74ad220c-5c39-450f-9b33-ad8c952f5e4e)

```javascript

<style scoped>
.friendCard {
  border: 1px solid #ccc;
  padding: 20px;
  margin-bottom: 10px;
  border-radius: 5px;
  background-color: #f9f9f9;
}
.txtBlock{
  display: inline-block;
  padding-right: 30px;
}

.friendCard button {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 10px 20px;
}
</style>
```
![image](https://github.com/leeyeoninha/inProg/assets/153468902/a5fa5ea9-acbd-4061-a341-ac9347612e69)
