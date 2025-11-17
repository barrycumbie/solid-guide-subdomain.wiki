# google VM Instance Config. 

```json
{
  "canIpForward": false,
  "confidentialInstanceConfig": {
    "enableConfidentialCompute": false
  },
  "cpuPlatform": "Intel Haswell",
  "creationTimestamp": "2025-11-16T18:16:05.772-08:00",
  "deletionProtection": false,
  "description": "",
  "disks": [
    {
      "architecture": "X86_64",
      "guestOsFeatures": [
        {
          "type": "UEFI_COMPATIBLE"
        },
        {
          "type": "VIRTIO_SCSI_MULTIQUEUE"
        },
        {
          "type": "GVNIC"
        },
        {
          "type": "SEV_CAPABLE"
        },
        {
          "type": "SEV_LIVE_MIGRATABLE_V2"
        }
      ],
      "type": "PERSISTENT",
      "licenses": [
        "projects/debian-cloud/global/licenses/debian-12-bookworm"
      ],
      "deviceName": "solid-guide-subdomain-machine",
      "autoDelete": true,
      "source": "projects/august-ensign-218919/zones/us-central1-a/disks/solid-guide-subdomain-machine",
      "index": 0,
      "boot": true,
      "kind": "compute#attachedDisk",
      "mode": "READ_WRITE",
      "interface": "SCSI",
      "diskSizeGb": "10"
    }
  ],
  "displayDevice": {
    "enableDisplay": false
  },
  "fingerprint": "42YXKUJlCxg=",
  "id": "195182073134660491",
  "keyRevocationActionType": "NONE",
  "kind": "compute#instance",
  "labelFingerprint": "pzBpbdzjubE=",
  "labels": {
    "goog-ops-agent-policy": "v2-x86-template-1-4-0"
  },
  "lastStartTimestamp": "2025-11-16T18:16:31.493-08:00",
  "machineType": "projects/august-ensign-218919/zones/us-central1-a/machineTypes/f1-micro",
  "metadata": {
    "fingerprint": "SZxwgr1SAwo=",
    "kind": "compute#metadata",
    "items": [
      {
        "value": "TRUE",
        "key": "enable-osconfig"
      },
      {
        "value": "bcumbie:ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHzdwzNvtW2H5ezDbnUxFcsgfdthOtvev5w8VrqQ06gZ bcumbie@CSM2-0244-MFXXH.main.local.una.edu",
        "key": "ssh-keys"
      }
    ]
  },
  "name": "solid-guide-subdomain-machine",
  "networkInterfaces": [
    {
      "stackType": "IPV4_ONLY",
      "name": "nic0",
      "network": "projects/august-ensign-218919/global/networks/default",
      "accessConfigs": [
        {
          "name": "External NAT",
          "type": "ONE_TO_ONE_NAT",
          "natIP": "34.56.120.230",
          "kind": "compute#accessConfig",
          "networkTier": "PREMIUM"
        }
      ],
      "subnetwork": "projects/august-ensign-218919/regions/us-central1/subnetworks/default",
      "networkIP": "10.128.0.5",
      "fingerprint": "atJ1t2PthKw=",
      "kind": "compute#networkInterface"
    }
  ],
  "reservationAffinity": {
    "consumeReservationType": "ANY_RESERVATION"
  },
  "resourceStatus": {
    "scheduling": {},
    "effectiveInstanceMetadata": {
      "vmDnsSettingMetadataValue": "ZonalOnly",
      "enableOsconfigMetadataValue": true
    }
  },
  "satisfiesPzi": true,
  "scheduling": {
    "onHostMaintenance": "MIGRATE",
    "provisioningModel": "STANDARD",
    "automaticRestart": true,
    "preemptible": false
  },
  "selfLink": "projects/august-ensign-218919/zones/us-central1-a/instances/solid-guide-subdomain-machine",
  "serviceAccounts": [
    {
      "email": "107804695636-compute@developer.gserviceaccount.com",
      "scopes": [
        "https://www.googleapis.com/auth/devstorage.read_only",
        "https://www.googleapis.com/auth/logging.write",
        "https://www.googleapis.com/auth/monitoring.write",
        "https://www.googleapis.com/auth/service.management.readonly",
        "https://www.googleapis.com/auth/servicecontrol",
        "https://www.googleapis.com/auth/trace.append"
      ]
    }
  ],
  "shieldedInstanceConfig": {
    "enableSecureBoot": false,
    "enableVtpm": true,
    "enableIntegrityMonitoring": true
  },
  "shieldedInstanceIntegrityPolicy": {
    "updateAutoLearnPolicy": true
  },
  "shieldedVmConfig": {
    "enableSecureBoot": false,
    "enableVtpm": true,
    "enableIntegrityMonitoring": true
  },
  "shieldedVmIntegrityPolicy": {
    "updateAutoLearnPolicy": true
  },
  "startRestricted": false,
  "status": "RUNNING",
  "tags": {
    "items": [
      "http-server",
      "https-server"
    ],
    "fingerprint": "6smc4R4d39I="
  },
  "zone": "projects/august-ensign-218919/zones/us-central1-a"
}
```