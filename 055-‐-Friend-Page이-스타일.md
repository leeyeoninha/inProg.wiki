## Friend 페이지

![image](https://github.com/leeyeoninha/inProg/assets/30648191/d967017d-5694-44d2-adef-0ae2ee0d40f4)
![image](https://github.com/leeyeoninha/inProg/assets/30648191/f1b424c4-f389-430e-9922-dfa4099b141e)


https://private-user-images.githubusercontent.com/153468902/332624250-128e3c74-e5ff-45c6-94a7-2616e5fc29cc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTY3Mjc5ODgsIm5iZiI6MTcxNjcyNzY4OCwicGF0aCI6Ii8xNTM0Njg5MDIvMzMyNjI0MjUwLTEyOGUzYzc0LWU1ZmYtNDVjNi05NGE3LTI2MTZlNWZjMjljYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTI2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUyNlQxMjQ4MDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hNDIxZGY1NDFlMmIyNWE2ZDg1YmI4NWQ5ZmM3NmM4ZjY3NzQwMWUyMDIzZjVmODFjNjM1ZjJlYzczMWNiMDMyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.efsAwL2NmJgAngvMGAFJFcPhTJniHsoLz8J9INJVgSc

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


## FriendCard 페이지

![image](https://github.com/leeyeoninha/inProg/assets/30648191/568bdd44-0133-4d10-b9e5-168e30e87bde)
![image](https://github.com/leeyeoninha/inProg/assets/30648191/8652f004-90c0-4220-9a37-01fdf522aa09)


```javascript
<template>
  <div class="friendCard">
    <p class="txtBlock">{{ friend.name }}는 {{ country }} 출신이며 {{ friend.age }}살입니다.</p>
    <button @click="$emit('deleteFriend')">Delete</button>
  </div>
</template>
```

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