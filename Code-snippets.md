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

Justify text align:

```kotlin
Text(
    text = shortDescription,
    textAlign = TextAlign.Justify,
    modifier = modifier.padding(start = 16.dp, end = 16.dp)
)
```

Change font size

```kotlin
Text(
    text = message,
    fontSize = 100.sp,
    lineHeight = 116.sp,
)
```

Align the text element to the center

```kotlin
Text(
    text = message,
    fontSize = 100.sp,
    lineHeight = 116.sp,
    textAlign = TextAlign.Center
)
```

Arrange or align the signature text composable so that it is aligned to the center of the screen:

```kotlin
Text(
    text = from,
    fontSize = 26.sp,
    modifier = Modifier
        .padding(16.dp)
        .align(alignment = Alignment.CenterHorizontally)
)
```

Align the Text to the right and set a padding

```kotlin
Text(
    text = from,
    fontSize = 36.sp,
    modifier = Modifier
        .padding(16.dp)
        .align(alignment = Alignment.End)
)
```

Arrange the text elements in a row

```kotlin
@Composable
fun GreetingText(message: String, from: String, modifier: Modifier = Modifier) {
    Row {
        Text(
            text = message,
            fontSize = 100.sp,
            lineHeight = 116.sp,
        )
        Text(
            text = from,
            fontSize = 36.sp
        )
    }
}
```

Arrange the text elements in a column


```kotlin
@Composable
fun GreetingText(message: String, from: String, modifier: Modifier = Modifier) {
    Column(modifier = modifier) {
        Text(
            text = message,
            fontSize = 100.sp,
            lineHeight = 116.sp
        )
        Text(
            text = from,
            fontSize = 36.sp
        )
    }
}
```

Align Column items to the centre

```kotlin
@Composable
fun GreetingText(message: String, from: String, modifier: Modifier = Modifier) {
    Column(
        verticalArrangement = Arrangement.Center,
        modifier = modifier.padding(8.dp)
    ) {
        // ...
    }
}
```

Align Column items to center:

```kotlin
Column(
        modifier = Modifier
            .fillMaxWidth()
            .fillMaxHeight(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
){
//...
}
```

Pass the modifier attribute(s) along with the modifier from the parent composable:

```kotlin
// onCreate
Surface(
    //...
) {
    GreetingText(
        message = "Happy Birthday Sam!",
        from = "From Emma",
        modifier = Modifier.padding(8.dp)
    )
}
```

```kotlin
@Composable
fun GreetingText(message: String, from: String, modifier: Modifier = Modifier) {
    Column(
        verticalArrangement = Arrangement.Center,
        modifier = modifier
    ) {
        // ...
    }
}
```

Add an Image component:

```kotlin
val image = painterResource(id = R.drawable.androidparty)
Image(
     painter = image,
     contentDescription = null,
     contentScale = ContentScale.Crop,
    alpha = 0.5f
)
```

A square layout

```kotlin

Column(...){
    // First row, which displays info on Text and Image composable functions
    Row(Modifier.weight(1f)) {
        // Quadrant to be displayed on first half of the screen
        ComposableInforCard(modifier = Modifier.weight(1f)...)
        // Quadrant to be displayed on second half of the screen
        ComposableInforCard(modifier = Modifier.weight(1f)...)
    }
    // Second row, which displays info on Row and Column composable functions
    Row(Modifier.weight(1f)) {
        ...
    }
}
```