---
searchHints:
  - floo
  - database
  - postgres
  - backend
  - cloud
  - db
---

# Floo Database Provider

<Ingress>
Connect your Ivy application to a Floo managed PostgreSQL database with automatic Entity Framework configuration.
</Ingress>

## Overview

Floo is a platform for building and running production web apps with your agent, with managed PostgreSQL, hosting, authentication, scheduled jobs, and storage. Each Floo app gets its own managed PostgreSQL database, and Ivy connects to it through the Npgsql provider, the same way it connects to any other PostgreSQL server. Learn more at the [Floo website](https://getfloo.com/).

## Adding a Database Connection

To set up a Floo database with Ivy, run the following command and choose `Postgres` when asked to select a DB provider:

```terminal
>ivy db add
```

You will be asked to name your connection, then prompted for a connection string. Paste the PostgreSQL connection string for your Floo app's database, which you can retrieve through the Floo dashboard, API, or MCP server. See the [Floo documentation](https://getfloo.com/docs/guides/mcp) for how to manage your app and its database.

Your connection string will look something like this:

```text
postgresql://[YOUR-USERNAME]:[YOUR-PASSWORD]@[YOUR-HOST]:5432/[YOUR-DATABASE]
```

In addition to the URI-style format, Ivy also supports the standard Entity Framework key-value format:

```text
Host=[YOUR-HOST];Database=[YOUR-DATABASE];Username=[YOUR-USERNAME];Password=[YOUR-PASSWORD]
```

Ivy CLI will automatically detect and convert URI-style connection strings to the key-value format. After conversion, your connection string will be stored in [.NET user secrets](../../02_Concepts/14_Secrets.md).

You can also provide the connection string directly:

```terminal
>ivy db add --provider Postgres --name MyFlooDb --connection-string "postgresql://[YOUR-USERNAME]:[YOUR-PASSWORD]@[YOUR-HOST]:5432/[YOUR-DATABASE]"
```

See [Database Overview](01_DatabaseOverview.md) for more information on adding database connections to Ivy.

## Configuration

Ivy treats Floo as a PostgreSQL provider, using the **Npgsql.EntityFrameworkCore.PostgreSQL** package. PostgreSQL supports multiple schemas, so when configuring your Floo database with Ivy, you will be prompted to select a schema from your database, or you can specify one directly using the `--schema` parameter:

```terminal
>ivy db add --provider Postgres --name MyFlooDb --schema public
```

## Security Best Practices

- **Keep your connection string secret**: it contains your database password, so store it in [.NET user secrets](../../02_Concepts/14_Secrets.md) or environment variables, never in source control
- **Use SSL connections** when your connection string offers them
- **Rotate credentials** through Floo if a connection string is ever exposed

## Troubleshooting

### Common Issues

**Connection Problems**

- Verify your Floo app and its database are running
- Use the current connection string for your app, including the correct host, database name, and credentials
- Check that the URI-style connection string was pasted in full, with no line breaks

## Related Documentation

- [Database Overview](01_DatabaseOverview.md)
- [PostgreSQL Provider](02_PostgreSql.md)
- [Supabase Provider](02_Supabase.md)
- [Official Floo Documentation](https://getfloo.com/docs/guides/mcp)
- [Npgsql Entity Framework Core Provider](https://www.npgsql.org/efcore/)
