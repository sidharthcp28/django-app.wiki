# Environment Configuration

To ensure the app runs smoothly, configure the following environment variables in a `.env` file:

## Example `.env` File

SECRET_KEY=your-secret-key DEBUG=True DATABASE_URL=postgres://user:password@localhost:5432/dbname ALLOWED_HOSTS=127.0.0.1,localhost


### Explanation
- **SECRET_KEY**: A secret key for your Django app.
- **DEBUG**: Set to `False` in production.
- **DATABASE_URL**: Database connection string.
- **ALLOWED_HOSTS**: List of allowed domains for the app.

Refer to [Django Environment Variables](https://docs.djangoproject.com/en/stable/topics/settings/) for more details.
