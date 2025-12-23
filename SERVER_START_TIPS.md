# Server Start Tips - Lessons Learned

## Problem Summary
During Segment 3, multiple attempts to start the dev server failed due to:
1. **Port conflicts** - Multiple existing vite processes (ports 5173, 5174, 5176)
2. **Incomplete process termination** - `pkill -f "vite.*dev"` didn't always kill all processes
3. **Insufficient wait time** - Server needs 5-10 seconds to fully start
4. **No verification** - Starting server without confirming it's actually listening

## Best Practices for Future Segments

### 1. Clean Process Termination
```bash
# More aggressive kill approach
pkill -9 -f "vite" 2>/dev/null
pkill -9 -f "pnpm dev" 2>/dev/null
sleep 3  # Ensure processes fully terminate
```

### 2. Port Management
```bash
# Check if port is in use
lsof -ti:5176
# Kill specific port
kill -9 $(lsof -ti:5176) 2>/dev/null
```

### 3. Reliable Server Start
```bash
# Start with explicit port and wait
pnpm dev --port 5178 --host 127.0.0.1 > /dev/null 2>&1 &
SERVER_PID=$!
sleep 8  # Give server adequate time to start
```

### 4. Verification Steps
```bash
# Check if server is listening
netstat -tuln | grep :5178
# Or with curl with longer timeout
curl -s -o /dev/null -w "%{http_code}" --max-time 15 http://127.0.0.1:5178
```

### 5. Alternative: Build + Preview
```bash
# More reliable than dev server for testing
pnpm build
pnpm preview --port 4173 --host 127.0.0.1 &
```

### 6. Process Management
```bash
# Store PID for cleanup
echo $SERVER_PID > .server.pid
# Later cleanup
kill -9 $(cat .server.pid) 2>/dev/null
```

## Recommended Workflow
1. **Clean**: Kill all existing vite/pnpm processes
2. **Wait**: Sleep 3-5 seconds for cleanup
3. **Start**: Use fresh port (5178+)
4. **Verify**: Wait 8-10 seconds, then test with curl
5. **Document**: Log successful start in INSTALL_LOG.md

## Key Insight
The dev server takes significant time to compile SvelteKit + Tailwind + Tiptap. Be patient and verify properly rather than assuming immediate availability.

---
*Generated from Segment 3 experience - Dec 22, 2025*
