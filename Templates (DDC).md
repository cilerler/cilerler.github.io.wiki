# Data Dictionary Catalog Template

| Schema | Field Name | Data Type | Length/Precision | Nullable | PK | FK | FK Reference | Default Value | Description | Sample Value | PII/Security | Notes |
| --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |  --- |
| dbo | UserID | INT |  | No | Yes | No |  | IDENTITY(1,1) | Unique identifier for the user. | 1001 | None | System-generated. |
| dbo | EmailAddress | NVARCHAR | 255 | No |  | No |  |  | User's primary email and login username. | user@example.com | PII-Confidential | Must be a valid email format. Unique index. |
| dbo | PasswordHash | NVARCHAR | 256 | No |  | No |  |  | Hashed and salted user password. | 0x2A... | Sensitive | Never store plain text. Use bcrypt or similar. |
| dbo | FirstName | NVARCHAR | 50 | Yes |  | No |  |  | User's first name. | John | PII-Confidential |  |
| dbo | IsActive | BIT | 1 | No |  | No |  | 1 | Flag indicating if the user account is active. | 1 | None | 1 = Active, 0 = Inactive. |
| dbo | CreatedDate | DATETIME2 | 7 | No |  | No |  | GETUTCDATE() | Timestamp when the user record was created (UTC). | 2025-06-26 14:30:00 | None |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
| dbo | OrderID | INT |  | No | Yes | No |  | IDENTITY(1,1) | Unique identifier for the order. | 54321 | None |  |
| dbo | UserID | INT |  | No |  | Yes | dbo.Users(UserID) |  | The user who placed the order. | 1001 | None | Cascades on delete. |
| dbo | OrderDate | DATETIME2 | 7 | No |  | No |  | GETUTCDATE() | Timestamp when the order was placed (UTC). | 2025-06-26 19:15:45 | None |  |
| dbo | TotalAmount | DECIMAL | 18, 2 | No |  | No |  |  | The total monetary value of the order. | 199.99 | None | Must be >= 0. |
| dbo | ShippingAddress | NVARCHAR | 500 | No |  | No |  |  | The full address where the order was shipped. | 123 Main St... | PII-Confidential |  |
