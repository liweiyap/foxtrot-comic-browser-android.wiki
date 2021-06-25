# Kotlin: Open Curly Braces

[(Source)](https://discuss.kotlinlang.org/t/sam-style-curly-brace-quirk/2385)

> This is because Kotlin doesn’t require semicolons for ending statements, so it has to “guess” where statements are ending. Your last example is interpreted like
```kotlin
val assertion: AlchemyAssertion<Account> = AlchemyAssertion;  
{
                
}
```
> and thus doesn’t work. I’d recommend to always put the “{” on the same line.