* From base folder build and push test smoker image 
* ` docker build -f apps/smoker/Dockerfile --platform linux/arm/v7  -t benjr70/smart_smoker:smokerTest .`
* ` docker push benjr70/smart_smoker/smoker:test`