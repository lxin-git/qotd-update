# Custom Headers Solution for EUM Monitoring

## Problem Statement

The qotd-load-generator simulates user traffic with different user IDs and IP addresses. However, custom headers (`x-qotd-user`, `X-Forwarded-For`, `x-realer-ip`) set in the proxy were not reaching the EUM (End User Monitoring) Acceptor.

### Root Cause

The EUM beacon requests are sent directly from the browser's JavaScript to the EUM Acceptor, bypassing the application proxy entirely. The proxy only intercepts requests from the browser to qotd-web, not the monitoring beacons.

```
Browser → qotd-web → Backend Services  ✓ (proxy intercepts)
Browser → EUM Acceptor                  ✗ (proxy does NOT intercept)
```

## Solution

Use Chrome DevTools Protocol (CDP) to inject custom headers directly at the browser level, ensuring they are included in ALL HTTP requests, including EUM beacons.

### Implementation Details

1. **Added `setCustomHeaders()` function** (usecaseExecutor.js:36-58)
   - Uses CDP's `Network.setExtraHTTPHeaders` command
   - Sets headers for all browser requests
   - Only works with Chrome (CDP is Chrome-specific)

2. **Modified `buildBrowser()` function** (usecaseExecutor.js:60-116)
   - Calls `setCustomHeaders()` after browser creation/retrieval
   - Includes browser type check to avoid errors with Firefox
   - Updates headers on every call, ensuring current user context

### Code Changes

```javascript
// New function to set headers via CDP
async function setCustomHeaders(browser) {
    if (!user) return;
    
    try {
        const cdpConnection = await browser.createCDPConnection('page');
        await cdpConnection.execute('Network.enable', {});
        await cdpConnection.execute('Network.setExtraHTTPHeaders', {
            headers: {
                'x-qotd-user': user.userId,
                'X-Forwarded-For': user.ip,
                'x-realer-ip': user.ip
            }
        });
        utils.log(`Set custom headers for user: ${user.userId}, IP: ${user.ip}`, null, "INFO");
    } catch (error) {
        utils.log(`Error setting custom headers: ${error.message}`, null, "ERROR");
    }
}

// In buildBrowser() - after browser creation/retrieval
if( user && _browser && process.env.USE_FIREFOX != "true" ) {
    await setCustomHeaders(_browser);
}
```

## Browser Compatibility

### Chrome (Default)
- ✅ **Fully Supported**: CDP injection works perfectly
- ✅ Custom headers are sent with all requests including EUM beacons
- ✅ EUM Acceptor receives `x-qotd-user` and `x-realer-ip` headers

### Firefox (USE_FIREFOX=true)
- ⚠️ **Not Supported**: Firefox does not support Chrome DevTools Protocol
- ℹ️ Header injection is skipped to prevent errors
- 💡 **Alternative**: If Firefox support is required, consider modifying qotd-web to forward headers to EUM beacons

## Usage

No additional configuration is required. The solution works automatically with the existing setup:

1. Load generator creates/reuses browser instance
2. `buildBrowser()` automatically sets headers for current user (Chrome only)
3. All browser requests include the custom headers
4. EUM Acceptor receives user identification headers

## Testing

To verify the solution is working:

1. Start the load generator with Chrome (default):
   ```bash
   node app.js
   ```

2. Check the logs for header injection confirmation:
   ```
   Set custom headers for user: Cassidy28, IP: 10.240.14.45
   ```

3. Monitor EUM Acceptor to verify it receives the custom headers:
   - `x-qotd-user`: User ID from usersLoad.json
   - `x-realer-ip`: Simulated client IP address


## Rebuild the Image
You can rebuild the Docker image of qotd-load via the Dockerfile.
Or we can make a simple update the existing image qotd-load image, for example:

`vim Dockerfile.realer`
```Dockerfile
FROM registry.gitlab.com/quote-of-the-day/qotd-load-generator:v5.1.0
COPY ./usecaseExecutor.js /app/usecaseExecutor.js
```

`docker build -t <my-registry>/qotd-load-generator:v5.1.0-realer -f Dockerfile.realer .`



## Technical Notes

- **CDP Connection**: Created per browser instance, not per request
- **Header Persistence**: Headers remain active for the browser session
- **User Switching**: Headers are updated on every `buildBrowser()` call
- **Error Handling**: Wrapped in try-catch to prevent crashes
- **Performance**: Minimal overhead, CDP commands are fast

## Related Files

- `usecaseExecutor.js`: Main implementation
- `proxy.js`: Original proxy (still used for qotd-web requests when USE_PROXY is set)
- `usersLoad.json`: User data with IPs for simulation
- `package.json`: Dependencies (selenium-webdriver 4.8.0+)

## References

- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [Selenium WebDriver CDP Support](https://www.selenium.dev/documentation/webdriver/bidirectional/chrome_devtools/)
- [Network.setExtraHTTPHeaders](https://chromedevtools.github.io/devtools-protocol/tot/Network/#method-setExtraHTTPHeaders)