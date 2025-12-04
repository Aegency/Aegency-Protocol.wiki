## Exchange
- HTTP/HTTPS (Web-Communikation)
- TCP/IP (Basis)
- WebSocket (Realtime-Communication)

## Discovery
- DHT (Discovery)
- DNS (Discovery)

## Node Registration

## Registry-Integration
1. **Service-Registrierung**:
   ```json
   {
     "service_name": "execution-node-1",
     "service_type": "execution",
     "endpoint": "wss://node1.aegency.net/ws",
     "capabilities": ["python", "docker", "gpu"],
     "metadata": {
       "location": "EU",
       "performance_metrics": {},
       "availability": 0.95
   }
   ```

2. **Health-Check-Protokoll**:
   - Every 30s a Status-Update
   - Last-Metrics-Reporting
   - Resource-Utilization
