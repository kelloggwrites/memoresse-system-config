# Memoresse System Configuration

This repository contains system-level configuration files for Memoresse deployments.

## Files

### `status.json`
Controls system-wide authorization and deployment validation.

**Fields:**
- `system_status`: `"active"` or `"disabled"` - Global system state
- `authorized_domains`: Array of domains authorized to run Memoresse
- `last_updated`: ISO timestamp of last configuration update
- `message`: Human-readable status message
- `version`: Configuration schema version
- `emergency_contact`: Contact for system issues

## Usage

This configuration is automatically checked by Memoresse deployments for:
- System authorization validation
- Domain whitelist enforcement  
- Emergency shutdown capabilities

**Security Note:** Changes to this repository affect all Memoresse deployments globally.

## Emergency Procedures

### Global System Disable
```json
{
  "system_status": "disabled",
  "message": "System maintenance in progress"
}
```

### Domain Blocking
Remove unauthorized domains from `authorized_domains` array.

### Re-enable System
```json
{
  "system_status": "active", 
  "message": "System operational"
}
```

---
*This repository is part of the Memoresse family memory preservation platform.*
