# `{steem_profile_author}`
**Applies to:** [[steem-posts.html]]

This placeholder will be replaced with the username of the posts author, where ever it appears in the template.

## Example 1: Creating a link to the users profile
In this example, we use this placeholder, along with {[[steem_posts_permlink]]} to make {[[steem_posts_title]]} a link to the full version of the post.

    <a href="javascript:getSteemProfile('{steem_posts_author}');">{steem_posts_author}</a>

Which for a given post will be rendered as: 

    <a href="javascript:getSteemProfile('antonchanning');">antonchanning</a>

Back to [[Full-HTML-template-reference]]