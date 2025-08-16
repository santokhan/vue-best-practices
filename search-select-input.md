# Team Member Search Component

A **custom Vue 3 component** for searching and selecting a team member from a list. It supports live filtering, shows member avatars, and emits the selected member to the parent.

---

## 📦 Props

This component does **not accept props**, but it emits events when a member is selected.

---

## 🎯 Emits

| Event Name | Payload      | Description                                                                                 |
| ---------- | ------------ | ------------------------------------------------------------------------------------------- |
| `select`   | `TeamMember` | Emitted when a team member is selected from the dropdown. The full member object is passed. |

---

## 🖥️ Template Usage

```vue
<TeamMemberSearch @select="handleSelect" />
```

---

## 📝 Example

```vue
<template>
  <TeamMemberSearch @select="onMemberSelect" />
</template>

<script setup>
import TeamMemberSearch from '@/components/TeamMemberSearch.vue'

const onMemberSelect = (member) => {
  console.log('Selected member:', member)
}
</script>
```

---

## ⚙️ Features

* **Searchable input**: Filters team members as you type.
* **Dropdown list**: Shows filtered members dynamically.
* **Avatar support**: Displays member images alongside names.
* **Click outside detection**: Dropdown closes automatically if the user clicks outside.
* **Lightweight**: Simple and reusable.

---

## 🧩 Component Structure

### Template

```vue
<div class="relative grow">
  <!-- Search input -->
  <input
    type="search"
    v-model="search"
    class="focus:outline-none w-full px-0.5"
    placeholder="Search team member..."
  />

  <!-- Dropdown options -->
  <div v-if="search" class="absolute z-20 mt-1 w-full bg-white border border-light rounded-lg shadow-lg max-h-60 overflow-y-auto">
    <template v-for="member in team_members.filter(filterFunc)" :key="member.id">
      <button
        type="button"
        @click="selectMember(member)"
        class="flex items-center gap-2 px-3 py-2 text-sm cursor-pointer hover:bg-gray-100 w-full"
      >
        <img :src="member.image" alt="" class="size-5 rounded-full" />
        <span>{{ member.first_name }} {{ member.last_name }}</span>
      </button>
    </template>
  </div>
</div>
```

---

### Script Setup

```ts
import { team_members } from '@/stores/team-members'
import { ref, onMounted } from 'vue'

const emit = defineEmits(['select'])
const search = ref('')
const dropdownOpen = ref(false)

const selectMember = (member) => {
  dropdownOpen.value = false
  emit('select', member)
}

onMounted(() => {
  document.addEventListener('click', (e) => {
    if (!e.target.closest('.relative')) dropdownOpen.value = false
  })
})

const filterFunc = (m) => {
  const needle = search.value?.toLowerCase()
  let name = ''
  if (m?.first_name) name += m.first_name.toLowerCase()
  if (m?.last_name) name += m.last_name.toLowerCase()
  return name.includes(needle)
}
```

---

## 🧑‍💻 TeamMember Type

```ts
export type TeamMember = {
  id?: number
  first_name: string
  last_name: string
  role: string
  image: string
  email: string
  phone: string
  rating: number
  dob: string
}
```

---

## 💡 Notes

* Ensure the `team_members` array is imported and available.
* Works best with images (`member.image`) in a circular format (`rounded-full`).
* Dropdown automatically hides when clicking outside the component.

---

## 🌟 Example Team Members Data

```ts
export const team_members: TeamMember[] = [
  {
    id: 1,
    first_name: 'Alice',
    last_name: 'Johnson',
    role: 'Team Member',
    image: 'https://i.pravatar.cc/300?u=alice',
    email: 'alice.johnson@example.com',
    phone: '+1234567890',
    rating: 4.7,
    dob: '1990-05-12'
  },
  {
    id: 2,
    first_name: 'Bob',
    last_name: 'Smith',
    role: 'Team Member',
    image: 'https://i.pravatar.cc/300?u=bob',
    email: 'bob.smith@example.com',
    phone: '+1234567891',
    rating: 4.5,
    dob: '1988-11-23'
  }
]
```

---

This component is perfect for **admin dashboards, team management pages, or any scenario where selecting users dynamically is needed**.
