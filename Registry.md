### Service-Metadaten Schema
```json
{
  "service_id": "uuid",
  "service_type": "agent|execution|data|storage|registry|identity|reputation",
  "provider_did": "did:aegency:provider123",
  "endpoints": [
    {
      "protocol": "websocket|http|libp2p",
      "url": "wss://node.example.com/ws",
      "priority": 1
    }
  ],
  "capabilities": {
    "supported_languages": ["python", "javascript", "rust"],
    "compute_resources": {
      "cpu_cores": 8,
      "memory_gb": 16,
      "gpu_available": true
    },
    "storage_capacity": "1TB",
    "data_types": ["tabular", "time_series", "images"]
  },
  "performance_metrics": {
    "uptime": 0.995,
    "latency_ms": 50,
    "throughput_mbps": 100
  },
  "compliance": {
    "gdpr_compliant": true,
    "data_sovereignty": "EU",
    "certifications": ["ISO27001"]
  },
  "pricing_model": {
    "currency": "EUR|AEG|stablecoin",
    "compute_per_hour": 0.05,
    "storage_per_gb_month": 0.01
  }
}
```

## Health Monitoring

### Health-Check Endpoints
- `/health` - Basic service status
- `/metrics` - Performance metrics
- `/capabilities` - Current capabilities

### Monitoring Protocol
- **Heartbeat**: Alle 30 Sekunden
- **Metrics Collection**: CPU, Memory, Network
- **Alert System**: Bei Ausfällen oder Degradation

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