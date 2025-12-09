# Data Model

# ZeroDB Data Model for WebApp

Based on the requirements for a web application with user authentication, here's a comprehensive data model:

```json
{
  "database_type": "zerodb",
  "version": "1.0.0",
  "application": {
    "name": "WebApp",
    "type": "web_application",
    "features": ["user_authentication"]
  },
  "tables": [
    {
      "name": "User",
      "table_type": "sql",
      "description": "User accounts with authentication credentials and profile information",
      "fields": [
        {
          "name": "id",
          "type": "UUID",
          "primary_key": true,
          "description": "Unique user identifier"
        },
        {
          "name": "email",
          "type": "String",
          "nullable": false,
          "unique": true,
          "indexed": true,
          "max_length": 255,
          "pattern": "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$",
          "description": "User email address (used for login)"
        },
        {
          "name": "hashed_password",
          "type": "String",
          "nullable": false,
          "max_length": 255,
          "description": "Bcrypt hashed password"
        },
        {
          "name": "full_name",
          "type": "String",
          "nullable": true,
          "max_length": 255,
          "description": "User's full name"
        },
        {
          "name": "username",
          "type": "String",
          "nullable": true,
          "unique": true,
          "indexed": true,
          "max_length": 50,
          "min_length": 3,
          "pattern": "^[a-zA-Z0-9_-]+$",
          "description": "Optional unique username"
        },
        {
          "name": "avatar_url",
          "type": "String",
          "nullable": true,
          "max_length": 500,
          "description": "URL to user's profile picture"
        },
        {
          "name": "is_active",
          "type": "Boolean",
          "default": true,
          "indexed": true,
          "description": "Account active status"
        },
        {
          "name": "is_verified",
          "type": "Boolean",
          "default": false,
          "description": "Email verification status"
        },
        {
          "name": "email_verified_at",
          "type": "DateTime",
          "nullable": true,
          "description": "Timestamp of email verification"
        },
        {
          "name": "last_login_at",
          "type": "DateTime",
          "nullable": true,
          "indexed": true,
          "description": "Last successful login timestamp"
        },
        {
          "name": "last_login_ip",
          "type": "INET",
          "nullable": true,
          "description": "IP address of last login"
        },
        {
          "name": "failed_login_attempts",
          "type": "Integer",
          "default": 0,
          "description": "Counter for failed login attempts"
        },
        {
          "name": "locked_until",
          "type": "DateTime",
          "nullable": true,
          "description": "Account lock expiration timestamp"
        },
        {
          "name": "preferences",
          "type": "JSON",
          "nullable": true,
          "description": "User preferences and settings"
        },
        {
          "name": "metadata",
          "type": "JSON",
          "nullable": true,
          "description": "Additional user metadata"
        },
        {
          "name": "created_at",
          "type": "DateTime",
          "default": "now()",
          "description": "Account creation timestamp"
        },
        {
          "name": "updated_at",
          "type": "DateTime",
          "default": "now()",
          "on_update": "now()",
          "description": "Last update timestamp"
        },
        {
          "name": "deleted_at",
          "type": "DateTime",
          "nullable": true,
          "description": "Soft delete timestamp"
        }
      ],
      "indexes": [
        {
          "name": "idx_user_email",
          "fields": ["email"],
          "type": "btree",
          "unique": true
        },
        {
          "name": "idx_user_username",
          "fields": ["username"],
          "type": "btree",
          "unique": true
        },
        {
          "name": "idx_user_active",
          "fields": ["is_active", "is_verified"],
          "type": "btree",
          "where": "deleted_at IS NULL"
        },
        {
          "name": "idx_user_last_login",
          "fields": ["last_login_at"],
          "type": "btree"
        }
      ],
      "vector_index": {
        "enabled": false
      }
    },
    {
      "name": "UserSession",
      "table_type": "memory",
      "description": "Active user sessions with automatic expiration",
      "ttl": 3600,
      "fields": [
        {
          "name": "session_id",
          "type": "String",
          "primary_key": true,
          "description": "Unique session identifier (JWT token ID or session token)"
        },
        {
          "name": "user_id",
          "type": "UUID",
          "nullable": false,
          "indexed": true,
          "description": "Reference to User.id"
        },
        {
          "name": "ip_address",
          "type": "INET",
          "nullable": true,
          "description": "Client IP address"
        },
        {
          "name": "user_agent",
          "type": "String",
          "nullable": true,
          "description": "Client user agent string"
        },
        {
          "name": "device_info",
          "type": "JSON",
          "nullable": true,
          "description": "Device and browser information"
        },
        {
          "name": "last_activity",
          "type": "DateTime",
          "default": "now()",
          "description": "Last activity timestamp"
        },
        {
          "name": "data",
          "type": "JSON",
          "nullable": true,
          "description": "Additional session data"
        }
      ]
    },
    {
      "name": "RefreshToken",
      "table_type": "sql",
      "description": "Refresh tokens for JWT authentication",
      "fields": [
        {
          "name": "id",
          "type": "UUID",
          "primary_key": true,
          "description": "Unique token identifier"
        },
        {
          "name": "user_id",
          "type": "UUID",
          "nullable": false,
          "indexed": true,
          "description": "Reference to User.id"
        },
        {
          "name": "token_hash",
          "type": "String",
          "nullable": false,
          "unique": true,
          "indexed": true,
          "max_length": 255,
          "description": "Hashed refresh token"
        },
        {
          "name": "device_id",
          "type": "String",
          "nullable": true,
          "max_length": 255,
          "description": "Device identifier for multi-device support"
        },
        {
          "name": "ip_address",
          "type": "INET",
          "nullable": true,
          "description": "IP address when token was created"
        },
        {
          "name": "user_agent",
          "type": "String",
          "nullable": true,
          "description": "User agent when token was created"
        },
        {
          "name": "expires_at",
          "type": "DateTime",
          "nullable": false,
          "indexed": true,
          "description": "Token expiration timestamp"
        },
        {
          "name": "revoked_at",
          "type": "DateTime",
          "nullable": true,
          "description": "Token revocation timestamp"
        },
        {
          "name": "created_at",
          "type": "DateTime",
          "default": "now()",
          "description": "Token creation timestamp"
        }
      ],
      "indexes": [
        {
          "name": "idx_refresh_token_hash",
          "fields": ["token_hash"],
          "type": "btree",
          "unique": true
        },
        {
          "name": "idx_refresh_token_user",
          "fields": ["user_id", "expires_at"],
          "type": "btree"
        },
        {
          "name": "idx_refresh_token_active",
          "fields": ["user_id", "expires_at"],
          "type": "btree",
          "where": "revoked_at IS NULL AND expires_at > NOW()"
        }
      ],
      "vector_index": {
        "enabled": false
      }
    },
    {
      "name": "PasswordResetToken",
      "table_type": "sql",
      "description": "Password reset tokens with expiration",
      "fields": [
        {
          "name": "id",
          "type": "UUID",
          "primary_key": true,
          "description": "Unique token identifier"
        },
        {
          "name": "user_id",
          "type": "UUID",
          "nullable": false,
          "indexed": true,
          "description": "Reference to User.id"
        },
        {
          "name": "token_hash",
          "type": "String",
          "nullable": false,
          "unique": true,
          "indexed": true,
          "max_length": 255,
          "description": "Hashed reset token"
        },
        {
          "name": "expires_at",
          "type": "DateTime",
          "nullable": false,
          "indexed": true,
          "description": "Token expiration timestamp (typically 1 hour)"
        },
        {
          "name": "used_at",
          "type": "DateTime",
          "nullable": true,
          "description": "Timestamp when token was used"
        },
        {
          "name": "ip_address",
          "type": "INET",
          "nullable": true,
          "description": "IP address of reset request"
        },
        {
          "name": "created_at",
          "type": "DateTime",
          "default": "now()",
          "description": "Token creation timestamp"
        }
      ],
      "indexes": [
        {
          "name": "idx_password_reset_token",
          "fields": ["token_hash"],
          "type": "btree",
          "unique": true
        },
        {
          "name": "idx_password_reset_user",
          "fields": ["user_id", "expires_at"],
          "type": "btree"
        },
        {
          "name": "idx_password_reset_active",
          "fields": ["expires_at"],
          "type": "btree",
          "where": "used_at IS NULL AND expires_at > NOW()"
        }
      ],
      "vector_index": {
        "enabled": false
      }
    },
    {
      "name": "EmailVerificationToken",
      "table_type": "sql",
      "description": "Email verification tokens",
      "fields": [
        {
          "name": "id",
          "type": "UUID",
          "primary_key": true,
          "description": "Unique token identifier"
        },
        {
          "name": "user_id",
          "type": "UUID",
          "nullable": false,
          "indexed": true,
          "description": "Reference to User.id"
        },
        {
          "name": "email",
          "type": "String",
          "nullable": false,
          "indexed": true,
          "max_length": 255,
          "description": "Email address to verify"
        },
        {
          "name": "token_hash",
          "type": "String",
          "nullable": false,
          "unique": true,
          "indexed": true,
          "max_length": 255,
          "description": "Hashed verification token"
        },
        {
          "name": "expires_at",
          "type": "DateTime",
          "nullable": false,
          "indexed": true,
          "description": "Token expiration timestamp (typically 24 hours)"
        },
        {
          "name": "verified_at",
          "type": "DateTime",
          "nullable": true,
          "description": "Timestamp when email was verified"
        },
        {
          "name": "created_at",
          "type": "DateTime",
          "default": "now()",
          "description": "Token creation timestamp"
        }
      ],
      "indexes": [
        {
          "name": "idx_email_verification_token",
          "fields": ["token_hash"],
          "type": "btree",
          "unique": true
        },
        {
          "name": "idx_email_verification_user",
          "fields": ["user_id", "email"],
          "type": "btree"
        },
        {
          "name": "idx_email_verification_active",
          "fields": ["expires_at"],
          "type": "btree",
          "where": "verified_at IS NULL AND expires_at > NOW()"
        }
      ],
      "vector_index": {
        "enabled": false
      }
    },
    {
      "name": "AuditLog",
      "table_type": "sql",
      "description": "Security audit log for authentication events",
      "fields": [
        {
          "name": "id",
          "type": "UUID",
          "primary_key": true,
          "description": "Unique log entry identifier"
        },
        {
          "name": "user_id",
          "type": "UUID",
          "nullable": true,
          "indexed": true,
          "description": "Reference to User.id (null for failed login attempts)"
        },
        {
          "name": "event_type",
          "type": "Enum",
          "values": [
            "login_success",
            "login_failed",
            "logout",
            "password_reset_requested",
            "password_reset_completed",
            "password_changed",
            "email_verified",
            "account_locked",
            "account_unlocked",
            "token_refreshed",
            "token_revoked"
          ],
          "nullable": false,
          "indexed": true,
          "description": "Type of authentication event"
        },
        {
          "name": "email",
          "type": "String",
          "nullable": true,
          "indexed": true,
          "max_length": 255,
          "description": "Email address involved in the event"
        },
        {
          "name": "ip_address",
          "type": "INET",
          "nullable": true,
          "indexed": true,
          "description": "IP address of the request"
        },
        {
          "name": "user_agent",
          "type": "String",
          "nullable": true,
          "description": "User agent string"
        },
        {
          "name": "metadata",
          "type": "JSON",
          "nullable": true,
          "description": "Additional event metadata"
        },
        {
          "name": "created_at",
          "type": "DateTime",
          "default": "now()",
          "indexed": true,
          "description": "Event timestamp"
        }
      ],
