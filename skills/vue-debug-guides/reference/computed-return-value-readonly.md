---
title: 永远不要修改计算属性返回值
impact: HIGH
impactDescription: 修改计算值会导致静默失败和丢失更改
type: capability
tags: [vue3, computed, reactivity, immutability, common-mistake]
---

# 永远不要修改计算属性返回值

**影响级别：高** - 计算属性返回的值是派生状态 - 一个临时快照。修改此值会导致难以调试的错误。

**重要：** 在计算缓存保持有效期间，修改确实会持久化，但在重新计算时会丢失。危险在于不可预测的缓存失效时机——对计算依赖的任何更改都会触发重新计算，静默丢弃你的修改。这使得错误是间歇性的且难以重现。

每次源状态变化时，都会创建一个新快照。修改快照是无意义的，因为它将在下次重新计算时被丢弃。

## 任务清单

- [ ] 将计算返回值视为只读
- [ ] 更新源状态而不是计算值
- [ ] 如果需要双向绑定，使用可写计算属性
- [ ] 避免对计算数组使用数组修改方法（push、pop、splice、reverse、sort）

**错误代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const books = ref(['Vue Guide', 'React Handbook'])

const publishedBooks = computed(() => {
  return books.value.filter(book => book.includes('Guide'))
})

function addBook() {
  // 错误：修改计算值 - 更改会丢失！
  publishedBooks.value.push('New Book')
}

// 错误：修改计算数组
const sortedBooks = computed(() => books.value.filter(b => b))

function reverseBooks() {
  // 错误：这修改计算快照
  sortedBooks.value.reverse()
}
</script>
```

```vue
<script>
export default {
  data() {
    return {
      author: {
        name: 'John',
        books: ['Book A', 'Book B']
      }
    }
  },
  computed: {
    authorBooks() {
      return this.author.books
    }
  },
  methods: {
    addBook() {
      // 错误：修改计算值
      this.authorBooks.push('New Book')
    }
  }
}
</script>
```

**正确代码：**
```vue
<script setup>
import { ref, computed } from 'vue'

const books = ref(['Vue Guide', 'React Handbook'])

const publishedBooks = computed(() => {
  return books.value.filter(book => book.includes('Guide'))
})

function addBook(bookName) {
  // 正确：更新源状态
  books.value.push(bookName)
}

// 正确：在修改前创建副本用于显示
const sortedBooks = computed(() => {
  return [...books.value].sort()  // 在 sort 前展开以创建副本
})

const reversedBooks = computed(() => {
  return [...books.value].reverse()  // 在 reverse 前展开以创建副本
})
</script>
```

```vue
<script>
export default {
  data() {
    return {
      author: {
        name: 'John',
        books: ['Book A', 'Book B']
      }
    }
  },
  computed: {
    authorBooks() {
      return this.author.books
    }
  },
  methods: {
    addBook(bookName) {
      // 正确：更新源状态
      this.author.books.push(bookName)
    }
  }
}
</script>
```

## 用于双向绑定的可写计算属性

如果你确实需要"设置"计算值，使用可写计算属性：

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('John')
const lastName = ref('Doe')

// 带 getter 和 setter 的可写计算属性
const fullName = computed({
  get() {
    return `${firstName.value} ${lastName.value}`
  },
  set(newValue) {
    // 根据新值更新源状态
    const parts = newValue.split(' ')
    firstName.value = parts[0] || ''
    lastName.value = parts[1] || ''
  }
})

// 现在这有效：
fullName.value = 'Jane Smith'  // 更新 firstName 和 lastName
</script>
```

## 参考资料
- [Vue.js 计算属性 - 避免修改计算值](https://vuejs.org/guide/essentials/computed.html#avoid-mutating-computed-value)
- [Vue.js 计算属性 - 可写计算](https://vuejs.org/guide/essentials/computed.html#writable-computed)
