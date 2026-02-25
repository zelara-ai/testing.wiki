# Testing Module Wiki

## Purpose

Diagnostic and testing features for Zelara development and device communication validation.

## Features

### Image Inversion Test
- Tests full round-trip image processing pipeline
- Mobile captures/sends image → Desktop processes → Mobile receives result
- Validates WebSocket communication and base64 encoding

### Connection Diagnostics
- WebSocket connection status
- Latency measurements
- Token validation testing

## Architecture

- Mobile: React Native components
- Desktop: Tauri + React components
- Communication: WebSocket via DeviceLinkingService

## Usage

### Mobile App

1. Navigate to **Testing Module** from home screen
2. Check connection status (must be linked to Desktop first)
3. Click **Run Image Inversion Test**
4. View original and inverted images in modal

### Desktop App

1. Testing panel shows WebSocket server status
2. Displays connected device count
3. Shows test log with timestamps
4. All tests are initiated from mobile devices

## Technical Details

### Image Inversion Flow

1. Mobile: `TestingScreen` calls `DeviceLinkingService.sendImageInversionTest(base64Image)`
2. Service sends WebSocket message with task type `image_inversion_test`
3. Desktop: `device_linking.rs` receives message, calls `invert_image()`
4. Desktop: Uses `image` crate to decode, invert, re-encode
5. Desktop: Sends response with inverted base64 image
6. Mobile: Receives response, displays in modal

### WebSocket Protocol

**Request:**
```json
{
  "taskId": "task_1234567890_abc123",
  "taskType": "image_inversion_test",
  "payload": {
    "imageData": "base64_encoded_png...",
    "token": "pairing_token"
  },
  "timestamp": "2025-01-15T12:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "result": {
    "invertedImage": "base64_encoded_png...",
    "message": "Image inverted successfully"
  },
  "timestamp": "2025-01-15T12:00:01Z"
}
```

## Development

### Adding New Tests

1. **Mobile side:**
   - Add test button to `TestingScreen.tsx`
   - Implement test function that calls `DeviceLinkingService`
   - Handle response and display results

2. **Desktop side:**
   - Add new task type handler in `device_linking.rs`
   - Implement processing logic
   - Return `TaskResponse` with results

3. **Service layer:**
   - Add method to `DeviceLinkingService.ts`
   - Follow promise pattern with pending requests
   - Set timeout for long-running operations

### Example: Adding Echo Test

**Mobile (TestingScreen.tsx):**
```typescript
const testEcho = async () => {
  const result = await DeviceLinkingService.sendEchoTest("Hello!");
  Alert.alert('Echo', result.echo);
};
```

**Desktop (device_linking.rs):**
```rust
"echo_test" => {
    let message = payload["message"].as_str().unwrap_or("");
    TaskResponse {
        success: true,
        result: serde_json::json!({
            "echo": message
        }),
        timestamp: chrono::Utc::now().to_rfc3339(),
    }
}
```

**Service (DeviceLinkingService.ts):**
```typescript
async sendEchoTest(message: string): Promise<any> {
  if (!this.isConnected()) {
    throw new Error('Not connected to Desktop');
  }

  const taskId = `task_${Date.now()}_${Math.random().toString(36).substring(2, 9)}`;
  const request: TaskRequest = {
    taskId,
    taskType: 'echo_test',
    payload: { message, token: this.connectionInfo!.token },
    timestamp: new Date().toISOString(),
  };

  return new Promise((resolve, reject) => {
    this.pendingRequests.set(taskId, (response: TaskResponse) => {
      if (response.success) {
        resolve(response.result);
      } else {
        reject(new Error(response.result.error || 'Echo failed'));
      }
    });
    this.connection!.send(JSON.stringify(request));

    setTimeout(() => {
      if (this.pendingRequests.has(taskId)) {
        this.pendingRequests.delete(taskId);
        reject(new Error('Request timeout'));
      }
    }, 10000);
  });
}
```

## Future Enhancements

- [ ] Performance benchmarking tests
- [ ] Network latency measurements
- [ ] Battery usage monitoring
- [ ] Memory leak detection
- [ ] Automated test suite
- [ ] Test result history/logging
