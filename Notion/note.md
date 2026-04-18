  

Wellframe has had RLS for many years, so I'll focus on the changes we've made, how they might affect you, and what tools we provide to make it less troublesome.

  

Let me give a bit of context. **the rls is just an extra sql criteria automatically added to query if the query target(table) has rls policy, which means if table has no rls policy then it won’t be affect by .**~~From the database's point of view, there's nothing wrong with the query—there's just no data matching the search criteria.~~

Changes:

1. there is only one transaction manager, we used to have 4. Every query go through this transaction manager needs an identity to execute against the database. One identity has superpower—we call it the service user. It essentially represents the database and schema owner. This identity allows access to all data in the database, regardless of what RLS policy is applied to the table. we also has anotehr build in identity we call it rls_generic,This means trying to query data with the wrong identity or without a proper identity won't throw an exception or error; it'll just return nothing.
2. Default user: Previously, the default user was a superuser. Now it's replaced with a regular user named rsl_generic. So if no proper identity is provided, the query might return nothing instead of returning data matching the request parameters.
3. If the request body (gRPC only currently) indicates an authorization header is required, the error will fail fast if the server doesn't receive the auth header.
4. Queries failing RLS checks will fail silently. If you want a strong signal that throws an error instead of returning an empty result on a query, we have an annotation called RlsContextRequired. This annotation will throw an exception if no RLS is present in the current scope. the default identity will throw exception too because it’s fallback

Thread:

If you start a new thread, you need to pass the RLS Database Context to the new thread. It will not be automatically populated.