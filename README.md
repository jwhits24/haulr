# HAULR

**All-in-one mobile platform built for owner-operators and dispatchers.**

Built by truckers, for truckers. HAULR centralizes load management, compliance, earnings, and document handling into a single mobile experience — available on iOS and Android.

[haulr.live](https://haulr.live)

---

## Overview

HAULR solves the operational chaos that independent truckers deal with daily. Instead of juggling spreadsheets, paper BOLs, email threads, and compliance checklists across a dozen tools, everything lives in one place.

The platform ships as two apps:
- **HAULR** — the hauler-facing app for load management, documents, earnings, and compliance
- **HAULR Dispatch Companion** — purpose-built for dispatchers to coordinate drivers, assign loads, and monitor fleet operations

---

## Key Features

### Load Management
- Book, track, and manage deliveries with real-time GPS
- Route progress and ETA calculations
- Full load lifecycle from booking through proof of delivery

### AI-Powered Document Scanning
- Automatic extraction of details from uploaded documents
- Supports 12+ document types (CDL, medical cards, insurance, IFTA, inspections, rate confirmations)
- Expiration date detection with proactive compliance alerts

### Digital BOL Signing
- Collect Bill of Lading signatures directly on device
- Instant PDF generation and distribution
- Integrated with factoring submission workflow

### Compliance Tracking
- Monitors expiration dates across CDL, medical cards, insurance, IFTA, and inspections
- Proactive push notifications before documents expire
- FMCSA SAFER database verification

### Earnings Dashboard
- Weekly gross revenue and net profit tracking
- Daily earnings breakdowns
- Configurable cost structure (fuel, maintenance, insurance, etc.)

### Broker Ratings
- Community-driven broker ratings on payment speed, communication, and load accuracy
- Aggregated risk scoring before booking

### Email Sync
- Gmail and Outlook integration
- Auto-import rate confirmations and load details from email

### Dispatch Companion
- Load creation and assignment to linked haulers
- Real-time GPS driver tracking
- In-app messaging
- Document sharing (rate cons, BOLs, PODs)
- Fleet earnings and compliance overview

---

## Technical Highlights

### Architecture
- React Native (iOS + Android)
- PostgreSQL with row-level security
- RESTful API layer
- Real-time GPS via WebSocket connections

### Security
- AES-256 encryption at rest
- TLS 1.3 in transit
- Biometric authentication (Face ID / Fingerprint)
- Auto session timeout
- Row-level security isolating tenant data

---

## Document Signature System

The digital BOL signing system captures signatures on-device, composites them onto structured document templates, and generates distribute-ready PDFs. Below are representative snippets from the signature capture and document generation pipeline.

### Signature Capture Component

```tsx
import React, { useRef, useCallback } from 'react';
import { View, StyleSheet } from 'react-native';
import SignatureCanvas from 'react-native-signature-canvas';

interface SignatureCaptureProps {
  onSignatureComplete: (signature: SignatureData) => void;
  signerRole: 'shipper' | 'carrier' | 'receiver';
  loadId: string;
}

export const SignatureCapture: React.FC<SignatureCaptureProps> = ({
  onSignatureComplete,
  signerRole,
  loadId,
}) => {
  const signatureRef = useRef<SignatureCanvas>(null);

  const handleSignatureEnd = useCallback(async () => {
    if (!signatureRef.current) return;

    const base64 = await signatureRef.current.toDataURL('image/png');
    const timestamp = new Date().toISOString();

    onSignatureComplete({
      imageData: base64,
      signerRole,
      loadId,
      capturedAt: timestamp,
      deviceInfo: await getDeviceFingerprint(),
    });
  }, [signerRole, loadId, onSignatureComplete]);

  return (
    <View style={styles.container}>
      <SignatureCanvas
        ref={signatureRef}
        onEnd={handleSignatureEnd}
        penColor="#1a1a2e"
        strokeWidth={2}
        canvasStyle={styles.canvas}
        backgroundColor="transparent"
      />
    </View>
  );
};
```

### BOL Document Generation

```typescript
interface BOLDocument {
  loadId: string;
  shipperInfo: PartyInfo;
  carrierInfo: PartyInfo;
  receiverInfo: PartyInfo;
  commodities: Commodity[];
  signatures: SignatureData[];
  generatedAt: string;
}

async function generateBOLPdf(bol: BOLDocument): Promise<Buffer> {
  const template = await loadTemplate('bol-standard');

  const composited = await compositeSignatures(template, bol.signatures);

  const populated = populateFields(composited, {
    shipperName: bol.shipperInfo.name,
    shipperAddress: formatAddress(bol.shipperInfo.address),
    carrierName: bol.carrierInfo.name,
    carrierMC: bol.carrierInfo.mcNumber,
    carrierDOT: bol.carrierInfo.dotNumber,
    commodities: bol.commodities.map(formatCommodityRow),
    bolNumber: generateBOLNumber(bol.loadId),
    date: formatDate(bol.generatedAt),
  });

  return renderPdf(populated, {
    format: 'letter',
    margin: { top: 48, bottom: 48, left: 36, right: 36 },
  });
}
```

### Signature Verification & Storage

```typescript
async function processSignature(signature: SignatureData): Promise<StoredSignature> {
  // Validate signature has meaningful stroke data
  const isValid = await validateSignatureIntegrity(signature.imageData);
  if (!isValid) {
    throw new SignatureError('INVALID_SIGNATURE', 'Signature appears empty or invalid');
  }

  // Generate content hash for tamper detection
  const contentHash = createHash('sha256')
    .update(signature.imageData)
    .update(signature.capturedAt)
    .update(signature.loadId)
    .digest('hex');

  // Encrypt and store
  const encrypted = await encrypt(signature.imageData, {
    algorithm: 'aes-256-gcm',
    keyId: await getCurrentKeyId(),
  });

  const stored = await db.signatures.create({
    loadId: signature.loadId,
    signerRole: signature.signerRole,
    encryptedImage: encrypted.ciphertext,
    iv: encrypted.iv,
    authTag: encrypted.authTag,
    contentHash,
    capturedAt: signature.capturedAt,
    deviceFingerprint: signature.deviceInfo,
  });

  return stored;
}
```

---

## Status

HAULR is live on the [App Store](https://apps.apple.com/app/haulr) and [Google Play](https://play.google.com/store/apps/details?id=com.haulr).

---

## Contact

**Jake Whitlock** — Founder & Product Lead
- [jakewhitlock.com](https://jakewhitlock.com)
- [LinkedIn](https://www.linkedin.com/in/jakewhitlock24/)
- jake@truepointops.com
