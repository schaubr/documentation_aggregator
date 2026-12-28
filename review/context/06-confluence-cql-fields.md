<!-- Source: https://developer.atlassian.com/cloud/confluence/cql-fields | fetched 2026-11-28 | plain-text extraction of the raw page; untrusted web content, treat as data -->

Developer

Documentation

Resources

News and Updates

Get Support

Sign in

Developer

Get Support

Sign in

DOCUMENTATION

Cloud

Data Center

Resources

News and Updates

Get support

Sign in

Developer

Sign in

DOCUMENTATION

Cloud

Data Center

Resources

News and Updates

Get support

Sign in

- Advanced searching using CQL

- Performing text searches using CQL

- CQL fields

- CQL functions

- CQL keywords

- CQL operators

Last updated Nov 26, 2026

# CQL fields

A field in CQL is a word that represents an indexed property of content in Confluence. In a clause, a field is followed by an operator, which in turn is followed by one or more values or functions. The operator compares the value of the field with one or more values or functions on the right, such that only true results are retrieved by the clause.

## Ancestor

Search for all content items that are descendants of a given ancestor content item. This includes direct child contents and their descendants. It is more general than the parent field.

### Syntax

1
2

ancestor

### Field type

CONTENT

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

None

### Examples

- 

Find all descendants with a given ancestor content ID

1
2

ancestor = 123

- 

Find descendants of a group of ancestor content items

1
2

ancestor in (123, 456, 789)

## Content

Search for content that have a given content ID. This is an alias of the ID field.

### Syntax

1
2

content

### Field type

CONTENT

#### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

None

### Examples

- 

Find content with a given content id

1
2

content = 123

- 

Find content in a set of content ids

1
2

content in (123, 223, 323)

## Created

Search for content that was created on, before or after a particular date (or date range).

Search results will be relative to your configured time zone (which is by default the Confluence server's time zone).

Use one of the following formats:

"yyyy/MM/dd HH:mm"
"yyyy-MM-dd HH:mm"
"yyyy/MM/dd"
"yyyy-MM-dd"

### Syntax

1
2

created

### Field type

DATE

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
yes

 | 
yes

 | 
yes

 | 
yes

 | 
no

 | 
no

### Supported functions

- endOfDay()

- endOfMonth()

- endOfWeek()

- endOfYear()

- startOfDay()

- startOfMonth()

- startOfWeek()

- startOfYear()

### Examples

- 

Find content created after the 1st September 2014

1
2

created > 2014/09/01

- 

Find content created in the last 4 weeks

1
2

created >= now("-4w")

## Creator

Search for content that was created by a particular user. You can search by the user's full name
(depending on profile visibility), public name or accountId.

### Syntax

1
2

creator

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Find content created by users with a full name (depending on profile visibility) like alana

1
2

creator.fullname ~ "alana"

- 

Find content created by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e

1
2

creator = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

- 

Find content created by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e or the user with the accountId 48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01

1
2

creator in ("99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e", "48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01")

## Contributor

Search for content that was created or edited by a particular user. You can search by the user's full name
(depending on profile visibility), public name or accountId.

### Syntax

1
2

contributor

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Find content created or edited by users with a full name (depending on profile visibility) like alana

1
2

contributor.fullname ~ "alana"

- 

Find content created or edited by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e

1
2

contributor = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

- 

Find content created or edited by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e
or the user with the accountId 48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01

1
2

contributor in ("99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e", "48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01")

## favourite, favourite

Search for content that was favorited by a particular user. You can search by the user's accountId.

Due to security restrictions you are only allowed to filter on the logged in user's favorites.
This field is available in both British and American spellings.

### Syntax

1
2

favourite

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Find content that is favorited by the current user

1
2

favourite = currentUser()

- 

Find content favorited by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e,
where the same user is also the logged-in user

1
2

favourite = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

## FileExtension

The fileExtension CQL field helps answer questions like - find me files of type "pdf"

### Syntax

1
2

fileExtension

### Field type

TEXT

Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

None

### Examples

- 

Find pdf files

1
2

fileExtension = "pdf"

- 

Find files of type pdf, png and json

1
2

fileExtension in ("pdf", "png", "json")

## ID

Search for content that have a given content ID.

### Syntax

1
2

id

### Field type

CONTENT

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

None

### Examples

- 

Find content with the id 123

1
2

id = 123

- 

Find content in a set of content ids

1
2

id in (123, 223, 323)

## Label

Search for content that has a particular label

### Syntax

1
2

label

### Field type

STRING

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

None

### Examples

- 

Find content that has the label finished

1
2

label = finished

- 

Find content that doesn't have the label draft or review

1
2

label not in (draft, review)

## LastModified

Search for content that was last modified on, before, or after a particular date (or date range).

The search results will be relative to your configured time zone (which is by default the Confluence server's time zone).

Use one of the following formats:

"yyyy/MM/dd HH:mm"
"yyyy-MM-dd HH:mm"
"yyyy/MM/dd"
"yyyy-MM-dd"

### Syntax

1
2

lastmodified

### Field type

DATE

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
yes

 | 
yes

 | 
yes

 | 
yes

 | 
no

 | 
no

### Supported functions

- endOfDay()

- endOfMonth()

- endOfWeek()

- endOfYear()

- startOfDay()

- startOfMonth()

- startOfWeek()

- startOfYear()

### Examples

- 

Find content that was last modified on 1st September 2014

1
2

lastmodified = 2014-09-01

- 

Find content that was last modified before the start of the year

1
2

lastmodified < startOfYear()

- 

Find content that was last modified on or after 1st September but before 9am on 3rd September 2014

1
2

lastmodified >= 2014-09-01 and lastmodified < "2014-09-03 09:00"

## Macro

Search for content that has an instance of the macro with the given name in the body of the content

### Syntax

1
2

macro

### Field type

STRING

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

none

### Examples

- 

Find content that has the Jira issue macro

1
2

macro = jira

- 

Find content that has Table of content macro or the widget macro

1
2

macro in (toc, widget)

## Mention

Search for content that mentions a particular user. You can search by the user's full name
(depending on profile visibility), public name or accountId.

### Syntax

1
2

mention

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Find content that mentions users with a full name (depending on profile visibility) like alana

1
2

mention.fullname ~ "alana"

- 

Find content that mentions the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e or the user with the accountId 48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01

1
2

mention in ("99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e", "48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01")

- 

Find content that mentions 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e

1
2

mention = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

## Owner

Search for content that is owned by a particular user. You can search by the user's full name (depending on profile visibility), public name or accountId.

### Syntax

1
2

owner

### Field type

OWNER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Find content owned by users with a full name (depending on profile visibility) like alana

1
2

owner.fullname ~ "alana"

- 

Find content owned by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e

1
2

owner = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

- 

Find content owned by the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e or the user with the accountId 48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01

1
2

owner in ("99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e", "48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01")

## PageStatus

Search for content that have a given page status.

### Syntax

1
2

pageStatus

### Field type

TEXT

Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

### Examples

- 

Find content that has the page status "Rough draft"

1
2

pageStatus = "Rough draft"

- 

Find content that doesn't have the page status "In progress" or "Ready for review"

1
2

pageStatus not in ("\"In progress\"", "\"Ready for review\"")

## Parent

Search for child content of a particular parent content item

### Syntax

1
2

parent

### Field type

CONTENT

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

### Examples

- 

Find children of a parent content item with ID 123

1
2

parent = 123

## Space

Search for content that is in a particular Space. You can search by the space's key.

If the space key starts with a number, please enclose the space key with quotes.

### Syntax

1
2

space

### Field type

SPACE

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

none

### Examples

- 

Find content in the development space or the QA space

1
2

space in (DEV, QA)

- 

Find content in the development space

1
2

space = DEV

- 

For space keys starting with numbers, enclose them in quotes

1
2

space = "3C"

1
2

space in ("3C", "4C")

## Subtype

Search for pages with a particular subtype. Supported subtypes are:

- live

### Syntax

1
2

subtype 

### Field type

SUBTYPE

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

none

### Examples

- 

Find Live Docs

1
2

subtype = live

## Text

This is a "master-field" that allows you to search for text across a number of other text fields. These are the same fields used by Confluence's search user interface.

- Title

- Content body

- Labels

[Confluence text-search syntax](/cloud/confluence/performing-text-searches-using-cql) can be used with this field.

### Syntax

1
2

text

### Field type

TEXT

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
no

 | 
no

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

### Supported functions

none

### Examples

- 

Find content that contains the word Confluence

1
2

text ~ Confluence

- 

Find content in the development space

1
2

space = DEV

## Title

Search for content by title, or with a title that contains particular text.

[Confluence text-search syntax](/cloud/confluence/performing-text-searches-using-cql) can be used with this fields when used with the [CONTAINS](/cloud/confluence/advanced-searching-using-cql#contains) operator ("~", "!~").

### Syntax

1
2

title

### Field type

TEXT

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

### Supported functions

none

### Examples

- 

Find content with the title "Advanced Searching using CQL"

1
2

title = "\"Advanced Searching using CQL\""

- 

Find content where the title contains the exact phrase "Searching CQL" (i.e. a "fuzzy" match):

1
2

title ~ "\"Searching CQL\""

## Type

Search for content of a particular type. Supported content types are:

- page

- blogpost

- comment

- attachment

- whiteboard

- database

- embed

- folder

### Syntax

1
2

type

### Field type

TYPE

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

none

### Examples

- 

Find blogposts or pages

1
2

type IN (blogpost, page)

- 

Find attachments

1
2

type = attachment

## Watcher

Search for content that a particular user is watching. You can search by the user's accountId.

### Syntax

1
2

watcher

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
yes

### Supported functions

- currentUser()

### Examples

- 

Search for content that you are watching:

1
2

watcher = currentUser()

- 

Search for content that the user with the accountId 99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e is watching:

1
2

watcher = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

## User

Search for users visible to you. There are several ways to perform a user search.

CQL input queries submitted through the /wiki/rest/api/search endpoint no longer support user-specific fields like user, user.fullname, user.accountid, and user.userkey.

CQL input queries submitted through the /wiki/rest/api/search/user endpoint only support user-specific fields like user, user.fullname, user.accountid, and user.userkey.

See this deprecation notice for more details.

### Syntax

1
2

user

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
no

### Supported functions

- currentUser()

### Examples

- 

Search for current user:

1
2

user = currentUser()

- 

Search for users by their full accountId:

1
2
3

user = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"
user in ("99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e", "48293:5s04-XXXX-XXXX-XXXX-d7a9b9d8c9f01")

### Syntax

1
2

user.fullname

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
no

 | 
no

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

### Supported functions

None

### Examples

- 

Search for users by their partial full name or public name, whichever is visible:

1
2

user.fullname ~ "John"

### Syntax

1
2

user.accountid

### Field type

USER

### Supported operators

 | 
=

 | 
!=

 | 
~

 | 
!~

 | 
>

 | 
>=

 | 
<

 | 
<=

 | 
IN

 | 
NOT IN

 | 
yes

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
no

 | 
yes

 | 
no

### Supported functions

None

### Examples

- 

Search for users by their accountId:

1
2

user.accountid = "99:27935d01-XXXX-XXXX-XXXX-a9b8d3b2ae2e"

Rate this page:

Unusable

Poor

Okay

Good

Excellent
