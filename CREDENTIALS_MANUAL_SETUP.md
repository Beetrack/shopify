# Manual Credentials Configuration - shopify

**⚠️ WARNING: This file contains actual credential values. DO NOT commit this file to git.**

This document provides step-by-step instructions for manually configuring all credentials that were migrated from hardcoded values to the secure credentials system.

## Repository Type
**Language**: ruby_rails

## Overview

All hardcoded credentials have been removed from the codebase and must now be configured using the secure credentials system.

## Commands

**View credentials:**
```bash
rails credentials:show --environment <environment>
```

**Edit credentials:**
```bash
rails credentials:edit --environment <environment>
```

## Step: Configure Production Credentials

**View current credentials:**
```bash
rails credentials:show --environment production
```

**Edit credentials:**
```bash
rails credentials:edit --environment production
```

Add the following (copy-paste ready):

```yaml
api_key: '65200c7340f5de62758677b990287eb6'
secret_key_base: '2dd6df88a04de03f1a52a258b66770acaef898365dab54d4352506d762c3ad07e1865747f50a4d10bd9bc76609bef5ad5b296da5b521ef1c44c32b2f4848c750'
```

## Security Notes

1. Master key files (`.key`) are automatically excluded from git via `.gitignore`
2. Encrypted credential files (`.yml.enc`) can be safely committed as they are encrypted
3. Master keys should be stored securely (e.g., AWS Secrets Manager, environment variables)
4. Never commit unencrypted credential files or master keys
5. **DELETE THIS FILE after configuring credentials** - it contains actual values
