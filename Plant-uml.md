------------------- RUNURIT -------------
@startuml

autonumber
actor user
user -> Website: Opens the website

activate Website
Website -> SignedIn: Creates an account

activate SignedIn

SignedIn -> cart: Adds an item to the cart
activate cart
cart -> cart: Adds or removes items
cart -> SignedIn: Closes cart

activate payment
cart -> payment: Confirms the cart

deactivate cart


activate system

payment -> system: Order is placed
deactivate payment

system -> SignedIn: Sends delivery information
SignedIn -> system: Gives the product a rating
deactivate system
SignedIn -> Website: User signs out
deactivate SignedIn
Website -> user: User closes the site
deactivate Website


@enduml

------------ KLASARIT -----------------------
@startuml

class Model {
  # Connects to db
  -Get(db)
  -Get_specific(id, db)
  -Set(Data,db)
}

'''MODEL CLASSES'''
'
class Account {
  id
  name
  hashed_password
  search_h_id
  purchase_h_id
  -Dump(self)
}

class Review {
  id
  owner_id
  score
  rev_text
  -Dump(self)
}

class Product {
  id
  company_id
  price
  type_id
  description
  image_link
  -Dump(self)
}


class Template {
  -Get(template)
}

class View {
  # Handles Logic
  -get(Data,db)
  -set(data, db)
  -create_page(data,html)
  -get_template(template_name)  
  -page_sorter(template, data)
  -name_based_search(name)
}


'View -- Mainpage
'View -- Review_page
'View -- User_page
'View -- Filtered_page


'Model -- Account
'Model -- Product
'Model -- Review

View -- Model
View -- Template

@enduml
