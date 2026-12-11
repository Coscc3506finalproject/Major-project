# 7. User Guide

This guide explains how to use Wanderlust as a guest (browsing listings and writing reviews) and as a host (listing a property and keeping it up to date). It works in any current browser (Chrome, Edge, Firefox or Safari) on a computer or a phone.

**Open the app:** https://major-project-lty1.onrender.com

> The app runs on Render's free plan, which puts it to sleep when nobody has used it for a while. If you see a dark "Application loading" screen, wait about a minute and the site will open.

All screenshots in this guide were taken on the live site above, and the labels in this guide (for example **Airbnb your home**, **Add** and **Edit button**) are the ones the live site shows. An updated version of the pages, which is not yet deployed, renames some of them (for example **List your home**) and fixes several of the limitations listed in 7.11. To run your own copy, follow the setup steps in [6, Development Codebase](06-codebase.md).

## 7.1 What you can do

| Without an account | With an account |
|---|---|
| Browse all listings | Everything on the left, plus: |
| Open a listing to see its photo, price, location, reviews and map | List your own property with a photo |
| Show prices including tax | Edit or delete your own listings |
| | Write reviews and delete your own reviews |

## 7.2 Browsing listings

The home page (**Explore** in the menu) shows every listing as a card with its photo, title and price per night. Click a card to open the listing.

![All listings page](screenshots/01-all-listings.jpg)

- The row of icons (Trending, Rooms, Iconic Cities and so on) shows the kinds of places on the site. They don't filter the list yet.
- The **Search destinations** box at the top is not part of this version: searching does not filter the listings yet.
- **Prices with tax:** turn on **Display total after taxes** to show "+18% GST" next to each price.

## 7.3 Creating an account

1. Click **Sign up** in the top right corner. The **SignUp on Wanderlust** page opens.
2. Enter a username, your email address and a password.
3. Click **Sign Up**.

![Sign up page](screenshots/02-sign-up-form.jpg)

The form checks each field before anything is sent. A field that is filled in correctly gets a green tick. An empty field, or an email address that isn't valid, turns red.

![Sign up form filled in](screenshots/03-sign-up-filled.jpg)

When the account is created you are logged in straight away and taken to the listings page with the message "Welcome to Wanderlust!". The menu now shows **Logout** instead of **Sign up** and **Login**.

If someone already uses that username or email address, the sign up page opens again with an error message. Choose a different one.

## 7.4 Logging in and out

1. Click **Login** in the top right corner. The **Sign In** page opens.
2. Enter your username and password.
3. Click the red button under the form. On this page it is labelled **Sign Up**, but it logs you in.

![Sign In page](screenshots/04-sign-in.jpg)

If the username or password is wrong, the page shows "Password or username is incorrect". Check both and try again.

If you were sent to this page because you tried to do something that needs an account (for example, clicking **Airbnb your home**), you go straight back to that page after logging in. Otherwise you see the listings page and "Welcome back!".

To log out, click **Logout** in the menu. You go back to the listings page with the message "Goodbye!". Close a message with its **×**.

![Logged out, with the "Goodbye!" message](screenshots/05-logged-out.jpg)

If you don't log out, you stay logged in for up to 7 days on that browser.

> There is no "forgot password" option yet. Keep a note of your password.

## 7.5 Viewing a listing

A listing page shows, from top to bottom:

- the title and photo
- the username of the owner (in italics)
- the description
- the price per night
- **Location:** the place, then the country

![Listing page](screenshots/06-listing-detail.jpg)

If you own the listing, **Edit** and **Delete** buttons appear under these details (see 7.7).

Further down, **Reviews** lists every review with the reviewer's username, a star rating and the comment.

![Reviews on a listing](screenshots/07-reviews.jpg)

At the bottom, the **Location** map shows a red pin at the listing's location. Click the pin to see the place name and the note "Exact Location will be provided after booking". Scroll to zoom in and out, and drag the map to move around.

![Location map](screenshots/08-listing-map.jpg)

## 7.6 Listing your property (hosts)

You need to be logged in. If you aren't, clicking **Airbnb your home** takes you to the Sign In page with the message "You must be signed in to create a listing!".

1. Click **Airbnb your home** in the menu. The **Create a New listing** form opens.
2. Fill in the fields:
   - **Title**: a short name for the place.
   - **Description**: what makes it special.
   - **Upload Image**: click **Choose File** and pick one photo (JPG or PNG).
   - **Price**: the price per night, 0 or more.
   - **Country**.
   - **Location**: a city or address. It is used to place the pin on the map.
3. Click **Add**.

![Create a New listing form](screenshots/09-new-listing-form.jpg)

If a required field is empty when you click **Add**, it turns red and nothing is sent. Fill it in and click **Add** again.

The photo uploads when you click **Add**, so wait a few seconds. When the listing is saved, you go back to all listings. You see the message "Successfully made a new listing!" and your new listing as a card.

![New listing saved](screenshots/10-listing-created.jpg)

## 7.7 Editing or deleting your listing

Only the owner of a listing can change or delete it. Anyone else who tries sees "You don't have permission to edit this listing!".

**To edit:**

1. Open your listing and click **Edit**. The **Edit your Listing** form opens with the current details, and shows the current photo under **Original Image**.

   ![Edit your Listing form, top](screenshots/11-edit-listing-top.jpg)

2. Change any of the details.
3. Under **Image**, click **Choose File** and pick a photo. The form needs a photo every time you save, so to keep the same picture, choose the same file again.
4. Click **Edit button** at the bottom of the form.

   ![Edit your Listing form, bottom](screenshots/12-edit-listing-bottom.jpg)

You return to the listing with the message "Successfully updated listing!".

> Changing the **Location** text on an existing listing does not move the pin on the map. To move the pin, create the listing again with the new address.

**To delete:** open your listing and click **Delete**. The listing and all of its reviews are removed straight away (there is no "Are you sure?" step), and you see "Successfully deleted listing!". This can't be undone.

## 7.8 Writing and deleting reviews

You need to be logged in to write a review. When you are, every listing page has a **Leave a Review** form under the listing details.

1. Under **Rating**, click a star to give 1 to 5 stars. If you don't pick one, the review is saved with 1 star.
2. Under **Comment**, write about your stay. A comment is required.
3. Click **Submit Review**.

The page reloads with the message "Created new review!" and your review appears under **Reviews** (see the picture in 7.5).

To delete one of your reviews, click **Delete** on it. The page reloads with "Successfully deleted review!". A **Delete** button shows on every review, but only the person who wrote a review can delete it. Anyone else sees "You don't have permission to delete this review!".

## 7.9 Using Wanderlust on a phone

The site adjusts to small screens:

- The menu folds into the ☰ button at the top right. Tap it to see Explore, Airbnb your home and the account links.
- Listings show one per row.

## 7.10 Messages and what they mean

| Message | What happened | What to do |
|---|---|---|
| You must be signed in to create a listing! | You tried to do something that needs an account (adding a listing, writing or deleting a review). | Log in or sign up. You'll be taken back afterwards. |
| Password or username is incorrect | The login details didn't match an account. | Check the spelling, including upper and lower case. |
| You don't have permission to edit this listing! | The listing belongs to someone else. | Only the owner can edit or delete it. |
| You don't have permission to delete this review! | The review was written by someone else. | You can only delete your own reviews. |
| Cannot find that listing! | The listing was deleted or the link is wrong. | Go back to Explore. |
| Page Not Found | The web address doesn't exist. | Use the menu to go back to the listings. |
| An error page naming a field | The server rejected the data, for example a missing description or a negative price. | Go back, correct that field and send the form again. |

## 7.11 Known limitations

These apply to the live site as it is now:

- **No search or filters.** The **Search destinations** box and the category icons (Trending, Rooms and so on) are shown but do nothing.
- **No password reset.** There is no "forgot password" option, so keep a note of your password.
- **Editing needs a photo every time.** To keep the same picture, choose the same file again.
- **Changing the location doesn't move the map pin.** The pin is set only when the listing is created.
- **No confirmation before deleting a listing.** **Delete** removes the listing and its reviews straight away.
- **Reviews default to 1 star** if you don't click a star.
- **One photo per listing**, in JPG or PNG format.
- **The login button is labelled "Sign Up"** on the Sign In page, but it logs you in.
- **Slow first load.** The free hosting plan puts the app to sleep when it isn't used, so the first visit can take about a minute.
