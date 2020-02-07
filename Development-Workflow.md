## Using the Node Server

From the frontend directory, run `npm run serve`. This will start a local development server on port `8080`. This server will hot reload your changes to any files under `frontend/`. This is all you need if you're making any changes that don't require the backend.

Usually you **will** want to run the backend so you can play with your changes against mock data. 

1. Open a new terminal
1. `cd` to `backend/`
1. Run `mvn spring-boot:run`

This will start the backend on port 8088 (notice it's not the same port as the frontend). The Node development server is configured to proxy any frontend requests with `/api/...` to port 8088.

## Contributing to the frontend

1. Create component
1. Write tests
1. Run tests
1. Publish Branch, open Pull Request
1. Repeat

## Contributing to the backend

1. Create component
1. Write tests
1. Run tests
1. Publish Branch, open Pull Request
1. Repeat
