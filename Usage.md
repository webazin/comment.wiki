# Setup a Model
`<?php`

`namespace App;`

`use webazin\comment\Traits\Commentable as Comment;`
`use Illuminate\Database\Eloquent\Model;`

`class Post extends Model implements Comment`
`{`
    `use Comment;`
`}`
`Create a comment`
`$user = User::first();`
`$post = Post::first();`

`$comment = $post->comment([`
    `'comment' => 'comment text'`
`], $user);`

`dd($comment);`
## Create or update a unique comment
`$user = User::first();`
`$post = Post::first();`

`$comment = $post->commentUnique([`
    `'comment' => 'comment text'`
`], $user);`

`dd($comment);`
## Update a comment
`$comment = $post->updateComment(1, [`
    `'comment' => 'comment text'`
`]);`
## Delete a comment:
`$post->deleteComment(1);`
`fetch the Sum comment:`
`$post->commentCount`

// $post->commentCount() also works for this.