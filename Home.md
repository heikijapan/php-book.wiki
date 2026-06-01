Here I have written down my notes about learning to code PHP

## the Principle of Least Privilege.

When developing an app, avoid giving every user or process the same permissions.

For example, a regular user who only needs to search or read data should not have permission to delete, create, or modify important records. Different user types should have different permission levels.

At the database level, you can also create separate MySQL users with limited privileges. For example, the main app user may only have `SELECT`, `INSERT`, `UPDATE`, and `DELETE` permissions on specific tables, while database migrations or admin tools may use a separate MySQL user with broader permissions such as `CREATE`, `ALTER`, or `DROP`.

This follows the **Principle of Least Privilege**, meaning each user, role, or process should only have the minimum permissions needed to do its job.

<ln>

- In production, show generic error messages to users, but log detailed technical errors privately. Detailed user-facing errors can leak sensitive system information and help attackers understand how your app works.
