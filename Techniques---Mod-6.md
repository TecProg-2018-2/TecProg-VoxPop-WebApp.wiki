# Examples

## Example 1 - Logging (T29)
**LogginService**

npm install @ngx-toolkit/logger --save

```ts
/**
 * Outputs an error message.
 */
error(message?: any, ...optionalParams: any[]) {}
 
/**
 * Outputs a warning message.
 */
warn(message?: any, ...optionalParams: any[]) {}
 
/**
 * Outputs an informational message.
 */
info(message?: any, ...optionalParams: any[]) {}
 
/**
 * Outputs a debug message.
 */
debug(message?: any, ...optionalParams: any[]) {}
 
/**
 * Outputs a message.
 */
log(message?: any, ...optionalParams: any[]) {}
```
**Examples**

```ts
this.logger.info('Error posting a Contact us message');
this.logger.error(error);
```

```ts
this.logger.info('Error status');
this.logger.info(statusRequest);
```