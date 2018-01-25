
# Enums

## Map (string) enum to array of its values
```ts
export enum ShipmentPickUpTime {
  PUT_NONE = "PUT_NONE",
  PUT_ANYTIME = "PUT_ANYTIME",
  PUT_MORNING = "PUT_MORNING",
  PUT_AFTERNOON = "PUT_AFTERNOON",
  PUT_NIGHT = "PUT_NIGHT",
}

const keys = Object.keys(ShipmentPickUpTime);
// eventualy use `Object.values(ShipmentPickUpTime);` to get the values instead

console.log(keys);
// output
[ 'PUT_NONE',
  'PUT_ANYTIME',
  'PUT_MORNING',
  'PUT_AFTERNOON',
  'PUT_NIGHT' ]


```

# Buildins

### Timeout and Interval

- https://github.com/Microsoft/TypeScript/issues/842#issuecomment-339860768
  - in node environment type is `NodeJS.Timer` use `global.setTimeout`
  - in **Browser** environment type is `number` use `window.setTimeout`

- **CONCLUSION**: when using timeout or interval use the `window` parental prefix
