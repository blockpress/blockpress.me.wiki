# `{steem_profile_author}`
**Applies to:** [[steem-posts.html]]

This placeholder will be replaced with the username of the posts author, where ever it appears in the template.

## Example 1: Creating a link to the user profile
In this example, we use this placeholder, along with {[[steem_posts_permlink]]} to make {[[steem_posts_title]]} a link to the full version of the post.

    <a href="javascript:steem_load('{&quot;show&quot;:&quot;post&quot;,&quot;user&quot;:&quot;{steem_posts_author}&quot;,&quot;postid&quot;:&quot;{steem_posts_permlink}&quot;}');">{steem_posts_title}</a>

Back to [[Full-HTML-template-reference]]