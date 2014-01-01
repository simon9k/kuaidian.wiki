### 1. 在HTTP GET 中修改数据是否合适？

Modifying data in an HTTP GET method is a security risk, as described in the blog post entry ASP.NET MVC Tip #46 – Don’t use Delete Links because they create Security Holes. Modifying data in a GET method also violates HTTP best practices and the architectural REST pattern, which specifies that GET requests should not change the state of your application. In other words, performing a GET operation should be a safe operation that has no side effects and doesn't modify your persisted data.

### 1. DRY ("Don't Repeat Yourself")
If you want to change the validation logic later, you can do so in exactly one place by adding validation attributes to the model 


### 1.