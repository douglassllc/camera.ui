# DOCKER DEPLOYMENT STEPS

NOTE: Must create the repository first on AWS ECR

1. Build: `npm build`
2. Publish to NPM: `npm publish`
3. Push Docker Images: `npm run docker:push`
