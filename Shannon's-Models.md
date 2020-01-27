## Medication Model

```js
data: {
  name: "Creon",
  dosage: {
    strength: "12,000 units",
    form: "capsule",
    amount: 2,
    take: {
      perDay: 3,
      perMeal: 1,
      perWake: 0,
      perSleep: 0,
      perAsNeeded: 0,
      perCustom: 0
    }
  },
  instructions: "take 2 capsules per meal per day",
  what: "pancreatic enzyme",
  why: "pancreatic cancer",
  when: {
    event: {
      meal: {
        before: [0, 0, 0],
        with: [1, 1, 1],
        after: [0, 0, 0],
      },
      wake: 0,
      sleep: 0
    },
    time: {
      AM: [0,0,0,0,0,0,0,0,0,0,0,0],
      PM: [0,0,0,0,0,0,0,0,0,0,0,0]
    }
}
```
```