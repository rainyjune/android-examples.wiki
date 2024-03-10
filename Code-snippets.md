Example of a composable function

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello $name!")
}
```

Example of a Preview

```kotlin
@Preview(showBackground = true)
@Composable
fun BirthdayCardPreview() {
    HappyBirthdayTheme {
        Greeting("Android")
    }
}
```

Change font size

```kotlin
Text(
    text = message,
    fontSize = 100.sp,
    lineHeight = 116.sp,
)
```