# API Reference

Here’s a list of API endpoints for the Django App:

## Endpoints
1. **Home**
   - **URL**: `/`
   - **Method**: GET
   - **Description**: Displays the home page.

2. **API Example**
   - **URL**: `/api/resource/`
   - **Method**: GET, POST
   - **Description**: Retrieves or creates a resource.
   - **Response**:
     ```json
     {
       "id": 1,
       "name": "Example",
       "status": "Active"
     }
     ```

3. **Admin Panel**
   - **URL**: `/admin/`
   - **Method**: GET
   - **Description**: Django admin panel for managing the app.

Add more endpoints as needed!
