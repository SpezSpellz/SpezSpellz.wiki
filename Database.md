Author Pawat Sarnchawanakit
Created: 13/11/2024
# Business selection and Analysis
## Business

### What is it?
Spezspellz is an online platform aims to create a unique space where individuals can share and discover various magical practices, including
spells, rituals, sacred foods, and more. By monetizing the platform through Google Ads, we plan to generate revenue while fostering a
community of like-minded individuals.  

### Activities
**Content Creation:**  
- Users will be able to create and share their own content, such as spell recipes, ritual instructions, or sacred food recipes via posts.  
- Each post can be assigned multiple tags, and one category, a title, timed notifications, the content in markdown, and attachments.  

**Community Engagement:**  
- Each post allows created for users, ask questions and discuss with each other via comments and replies, and learn from
one another's experiences.
- Furthermore, the user can rate whether the tags and/or category matches the post or not as well as leave reviews with stars.  

**Searching with a substring, tags, and categories and sorting results:**  
- The user may query for posts via a substring, tags, or category.  
- The user can also sort the results according to average review stars, success rate, time, and relevency.  

**User personalization:**  
- The user may create an account to personalize their settings, receive notifications, upload a profile picture to distinguish themselves alowing them to post comments, reviews, and posts.  
- The history of visited posts will be available on their profile page.  
- The user may change their settings to turn on/off certain notifications and prevent others from viewing their profile.  

### The need to collect data
**Data Collection**:
- When users create and share content (e.g., spells, rituals), the platform must collect data such as titles, tags, categories, content in Markdown format, attachments, and timestamps.  
- Users can leave comments and reviews, which require collecting data about user identities, comment content, star ratings, and timestamps.  
- For searching, sorting, and filters, the platform must collect and index data related to all posts, including their tags, categories, and user-generated content.
- User accounts require collecting personal data such as usernames, profile pictures, notification preferences, and the history of visited posts.

**Data Management**:
- Posts data needs to be stored in a structured format in a database to enable easy retrieval and display. This includes the ability to insert new posts, update existing ones, and delete posts when needed.  
- Managing comments, and reviews data involves organizing it to ensure that comments are linked to the correct posts and that reviews stars are aggregated for each post.  
- Efficient algorithms and database queries are necessary to handle user searches and sorting requests, which involve filtering and sorting large datasets based on various criteria (e.g., relevance, success rate).

**Data Usage**:
- The collected posts data is used to populate the platform, allowing users to discover new content from other users.  
- The comments and reviews data enhances community interaction, allowing users to engage with each other. It also informs users about the quality of content through ratings and reviews.  
- Users can quickly find relevant posts, improving their overall experience and engagement with the platform.  

## Database Design

### Initial Design

### Normalized

### UML

![UML Diagram](./images/DB_UML.png)

### Queries

***Upload a post***
```py
Spell.objects.create(
                creator=request.user,
                title=title,
                data=request.POST.get("data", ""),
                category=category,
                thumbnail=thumbnail
            )
HasTag.objects.create(tag=tag, spell=spell)
SpellNotification.objects.create(
                    message=request.POST.get(f"notimsg{i}"),
                    period=request.POST.get(f"notiev{i}"),
                    datetime=request.POST.get(f"notidate{i}")
                )
Attachment.objects.create(spell=spell, file=attach)
```

***Delete a post/anything***
```py
spell.delete()
```
```py
that_object.delete()
```

***Get rating of a category of a post***
```py
return post.ratecategory_set.filter(positive=True).count() - post.ratecategory_set.filter(positive=False).count()
```

***Get average stars of reviews of a post***
```py
avg_star = post.review_set.aggregate(Avg('star'))['star__avg']
if avg_star is None:
    avg_star = 9
return round(avg_star * .5 + .5, 2)
```

***Get average success rate of a post***
```py
rate_count = post.ratesuccess_set.all().count()
return ((post.ratesuccess_set.filter(
    positive=True,
).count()/rate_count) if rate_count != 0 else 1) * 100
```

**Get tags of a post sorted descending by their rating**
```py
return post.hastag_set.order_by("-rating")
```

**Get all post bookmarks of a user where the post have at least 1 timed notification**
```py
return user.bookmark_set.filter(
    spell__spellnotification__isnull=False
).distinct().all()
```

**Sort the posts by recent first**
```py
return spells.order_by("-id")
```

**Sort the posts by most comments**
```py
return spells.annotate(
            comment_count=Count('spellcomment')
        ).order_by('-comment_count')
```

**Sort the posts by most views**
```py
return spells.annotate(
            view_count=Count('spellhistoryentry')
        ).order_by('-view_count')
```

**Sort the posts by rating**
```py
return spells.annotate(
            average_rating=Avg('review__star')
        ).order_by('-average_rating')
```

**Sort the posts by category**
```py
return spells.filter(category__pk=selected_category)
```
## Database and application implementation

For this platform, we will use Django which abstracts database schema by using "Models", this abstraction allows you to connect to many types of databases.  
For this project, we will use Django with sqlite.  

**Application**

The application is available in this repo.  
The instructions to install and use the application is provided in the links in the **README.md** file.  
