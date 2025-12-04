# Registry & Discovery Mechanism

## Service Registry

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

## Discovery Protocol

### Query Mechanism
```json
{
  "query": {
    "service_type": "execution",
    "required_capabilities": ["python", "gpu"],
    "location_preference": "EU",
    "max_latency_ms": 100,
    "min_uptime": 0.99
  },
  "sort_by": ["latency", "reputation_score"],
  "limit": 10
}
```

### Response Format
```json
{
  "services": [
    {
      "service_id": "uuid",
      "score": 0.95,
      "matching_criteria": {
        "latency_ms": 45,
        "uptime": 0.998,
        "gdpr_compliant": true
      }
    }
  ]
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