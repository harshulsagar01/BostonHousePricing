##  Boston House Pricing Prediction


## Software & Tools Required

1. [Github Account](https://github.com)
2. [HerokuAccount](https:/heroku.com)
3. [VSCodeIDE](https://code.visualstudio.com/)
4. [GitCLI](https://git-scm.com/book/en/v2/Getting-Started-The-C0mmand-Line)

Create a new environment 

```
conda create -p vnew python==3.7 -y
```



## Live Demo

Try out the deployed web application here:  
**[Boston House Price Prediction App](https://bostonhousepricing-1-319p.onrender.com/)**

> *Note: This app is hosted on Render's free tier, so the first load after a period of inactivity may take around 50 seconds while the server wakes up.*

## Deployment & Tech Stack

- **Web Framework:** Flask & Gunicorn
- **Machine Learning:** Scikit-learn (`LinearRegression` & `StandardScaler`), Pandas, NumPy
- **Containerization:** Docker
- **CI/CD & Hosting:** Automated deployment via GitHub Actions → Render Web Service
