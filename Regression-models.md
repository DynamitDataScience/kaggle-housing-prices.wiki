# Regression vs. Classification

**Regression models** are used to represent relationships between input variables (for example, square footage, number of bedrooms, acreage, ...) and a _continuous_ output variable (for example, home sale price). This is in contrast to **Classification models**, which are used to capture relationships between input variables and a _discrete_ output variable (for example, whether or not a home will sell within one month of listing). Some machine-learning/statistical techniques are well-suited for regression models; others are well-suited for classification models.

# Common regression models

Here we list a few common regression models, discuss when you may want to use each method, and link resources for learning more about them. We will also mention how these methods are exposed via the `scikit-learn` API. 

## Linear regression
**Linear regression** is the simplest and, perhaps, most common regression technique in the universe. Some may think of it like some stone-age tool that we as a society have moved beyond. This is a mistake. Linear regression, when used appropriately, continues to be a very powerful tool. We will go into this model in a little more depth because many of the concepts here are common to lots of machine-learning models--at least in spirit. It's worth understanding this one well, because it will make understanding the other models easier too.

#### What is a linear regression model? 

Here's a made-up linear regression model:

(Housing Sale Price) = $100,000 + $7,000 * (Number of Bedrooms)

This linear model says that the Housing Sale Price is 100k plus 7k for each bedroom. This is probably a very bad model for sale price, but you get the idea. The numbers $100,000 and $7,000 are the _coefficients_ or _parameters_ of the model. The (Housing Sale Price) is the _response variable_ and (Number of Bedrooms) is the _input variable_. 

Now, in principle, you could have lots of input variables--even hundreds or thousands! Each of these would capture something about how the response variable is related to the input variables, and each would have an associated coefficient. For example we could augment the above model like:

(Housing Sale Price) = $100,000 
                     + $7,000 * (Number of Bedrooms) 
                     + $3/ft^2 * (Square Feet)

This model asserts that for each additional square foot, the predicted sale price goes up by $3. Simple stuff.

#### Fitting the model

You probably noticed that I just arbitrarily assigned numbers for the coefficients 100k, 7k and $3/ft^2. It's very unlikely that these are going to be the "best" choices for the coefficients if we want to use our model to describe actual housing sale prices. In machine-learning / statistics the way to proceed is to get some data on actual housing sales and choose the coefficients so that the our model "fits" the data the best. In other words, we choose coefficients so that the error of the model in predicting actual housing prices is minimized. This process is called _model fitting_. There are several ways to fit models, and we won't go into details here. But, by all means, feel free to go down the [rabbit hole](https://en.wikipedia.org/wiki/Gradient_descent).




