## General information
* [The Mistakes I Made As a Beginner Programmer](https://medium.com/edge-coders/the-mistakes-i-made-as-a-beginner-programmer-ac8b3e54c312) by 
Samer Buna  
* [7 daily practices of top developers](https://blog.developerpurpose.com/7-daily-practices-of-top-developers-510777a0a486) by Bennett Garner  

### Clean code  
* [Clean code for javascript](https://github.com/ryanmcdermott/clean-code-javascript) (but applicable for any language)  

### Git Messages
* [Commit messages guideline](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)  
* [conventional messages](https://www.conventionalcommits.org/en/v1.0.0/#summary)  

## TypeScript / JavaScript
### Testing
* [Javascript testing best practices](https://github.com/goldbergyoni/javascript-testing-best-practices)  

## Rust
### Take care that in `assert_eq()` the left value is the expected one
In order for us to better understand the code we follow the convention that the left value in `assert_eq` is the expected and the right value is the actual one. To quote ChatGPT:

> In Rust, when using the `assert_eq!()` macro, there is no strict convention on which value should be on the left and which should be on the right. However, it is common practice to put the expected value on the left and the actual value on the right. This practice is mainly for readability purposes and to make it clear to other developers what the expected outcome is.
