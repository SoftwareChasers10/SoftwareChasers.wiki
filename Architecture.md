# Architecture for MarketPlaceForTextbook Website

### Description of high level sections:
The below diagram is a high level description of our architecture. It involves the seller and buyer who triggers the event, interaction with the website.

![Untitled Diagram (6)](https://user-images.githubusercontent.com/30724296/84507108-9c0cbc00-acc0-11ea-9642-69ee442a4e5f.png)

### Description of viewpoints:

#### Scenario:

Below is a use case diagram of the website from the actors perspective.

![](https://i.imgur.com/fqi7XUa.jpg)

#### Physical view:

The Deployment diagram below consists of three devices the Web server which houses the website, User client which houses the Browser, and Database server which houses the Book database.

![](https://i.imgur.com/Clpm2Qq.jpg)

#### Development view:

The component diagram below illustrate the system components. The system has 2 components. The web browser check the books up for sale on book database through an interface.

![](https://i.imgur.com/QUAY0Ga.jpg)

#### Process view:

The activity diagrams below shows the features that we have been added.

1. Here we see the process of adding a book moving through to the database.

![](https://i.imgur.com/3xOSs8h.jpg)

2. Here we see the process of adding a book through to the buyer and the interaction between buyer and seller.

![](https://i.imgur.com/XFLYoz6.jpg)

3. The sequence diagram below shows how books are updated to the website.

![](https://i.imgur.com/5PNl5Kh.jpg)

#### Logical view:

The diagram below is Entity relationship diagram to help describe the logical view of our system. It shows a break down of different Entities and their attribute.
 
![](https://i.imgur.com/iwaPMIb.jpg)

2. The state diagram below shows the states of buying a book.

![](https://i.imgur.com/lLy2z3N.jpg)

#### Storyboard of how our website work and it help us in the development part.

![IMG-20200615-WA0012](https://user-images.githubusercontent.com/30724296/84648303-2180ae00-af05-11ea-970c-1e44958cda6f.jpg)



