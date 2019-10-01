# Add info table

```
CREATE TABLE IF NOT EXISTS info (
    api varchar(255) NOT NULL,
    user_id varchar(255) NOT NULL,
    UNIQUE KEY unique_api (api)
);
```