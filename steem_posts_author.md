# `{steem_profile_author}`
**Applies to:** [[steem-posts.html]]

This placeholder will be replaced with the username of the posts author, where ever it appears in the template.

## Example 1: Creating a link to the full post
In this example, we use this placeholder, along with {[[steem_posts_permlink]]} to make {[[steem_posts_title]]} a link to the full version of the post.

    <a href="javascript:steem_load('{&quot;show&quot;:&quot;post&quot;,&quot;user&quot;:&quot;{steem_posts_author}&quot;,&quot;postid&quot;:&quot;{steem_posts_permlink}&quot;}');">{steem_posts_title}</a>

Is might be rendered as: 

    <a href="javascript:steem_load('{&quot;show&quot;:&quot;post&quot;,&quot;user&quot;:&quot;antonchanning&quot;,&quot;postid&quot;:&quot;blockpress-can-load-a-stream-of-posts-module-loading-bug-fix&quot;}');">Blockpress: Can load a stream of posts + module loading bug fix</a>

Back to [[Full-HTML-template-reference]]