## 协变

```ts
interface Animal {}
interface Dog {}

let obj1: Animal
let obj2: Dog

obj1 = obj2 // 子赋值给父

let objs1: Array<Animal>
let objs2: Array<Dog>

objs1 = objs2 // 一一对应，不出错
```

## 逆变

```ts
interface Animal {}
interface Dog {}

let obj1: Animal
let obj2: Dog

obj1 = obj2 // 子赋值给父

let fn1: (arg: Animal) => void
let fn2: (arg: Dog) => void

fn1 = fn2 // 不可以
fn2 = fn1 // 可以

let animal: AnimalFn = (arg: Animal) => {}
let dog: DogFn = (arg: Dog) => {
  arg.break();
}

// 假设类型安全可以赋值
animal = dog;
// 那么animal在调用时约束的参数，缺少dog所需的参数，此时会导致错误
animal({name: 'cat'});
```
