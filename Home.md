# Private Content

Private Content is a plugin for WordPress that displays a portion of a post/page content only to users of a specific role or to a single or multiple users.

The action is performed using a shortcode, for example:

```text
[private role="administrator"]Text for administrators[/private]
```

* [Private Content](#private-content)
  * [Description](#description)
  * [The shortcode options](#the-shortcode-options)
    * [Available options for the shortcode](#available-options-for-the-shortcode)
    * [[role] Display a text portion to a certain role](#role-display-a-text-portion-to-a-certain-role)
      * [Text only for specific roles excluding other roles](#text-only-for-specific-roles-excluding-other-roles)
      * [[recipient] Text only for a specific user or multiple users](#recipient-text-only-for-a-specific-user-or-multiple-users)
      * [[custom_role] Display a text portion to a custom role](#custom_role-display-a-text-portion-to-a-custom-role)
    * [[reverse] Reverse the logic of hiding text](#reverse-reverse-the-logic-of-hiding-text)
    * [[align] Align style](#align-align-style)
    * [[alt] Alternate text for excluded users](#alt-alternate-text-for-excluded-users)
    * [[container] The HTML container for the text](#container-the-html-container-for-the-text)
  * [Capabilities created by Private Content plugin](#capabilities-created-by-private-content-plugin)
  * [Testing the shortcode](#testing-the-shortcode)

## Description

This plugin provides a shortcode to display a portion of a post or page content only to users of a specific role. For example, you can show the hidden text to Editors or to Authors or to any other WordPress role.

Please, note that an Administrator can read an Editor private content or a Subscriber private content, and so on. Same thing for Editor, Author, Contributor, and Subscriber: **a higher role can read a lower role content**, according to the following WordPress roles schema in descending order:

* Administrator
* Editor
* Author
* Contributor
* Subscriber

Also you can show the hidden text **only** to a certain role. For example, you can mark a text as visible only to Contributors and hide it to higher roles, such as Administrators or Editors and so on.

As of version 3.0 you can mark a text as visible only to a certain user, using his login name.

As of version 4.0 you can mark a text as visible to multiple users, using their login names comma separated.

As of version 4.3 you can use either the usual `private` shortcode or the extra `ubn_private`, in case the first is already in use.

As of version 5.0 you can use the new option `reverse` to change the logic of the `recipient` option. If `reverse` is activated, it will not allow users in `recipient` read the private note.

As of version 6.0 you can use custom roles.

## The shortcode options

### Available options for the shortcode

These are the available options for the shortcode, that will be explained in the next sections of this page:

* `role`
* `custom_role`
* `recipient`
* `reverse`
* `align`
* `alt`
* `container`

### [role] Display a text portion to a certain role

Accepted arguments:

* `administrator`
* `editor`
* `editor-only`
* `author`
* `author-only`
* `contributor`
* `contributor-only`
* `subscriber`
* `subscriber-only`
* `visitor-only`
* `none`
* `custom`

Display this text to Administrators:

```text
[private role="administrator"]Text for Administrators[/private]
```

Display this text to Administrators and Editors:

```text
[private role="editor"]Text for Editors[/private]
```

Display this text to Administrators, Editors, and Authors:

```text
[private role="author"]Text for Authors[/private]
```

Display this text to Administrators, Editors, Authors, and Contributors:

```text
[private role="contributor"]Text for Contributor[/private]
```

Display this text to Administrators, Editors, Authors, Contributors, and Subscribers:

```text
[private role="subscriber"]Text for Subscribers[/private]
```

#### Text only for specific roles excluding other roles

If you want to show a note only to a certain role, you have to use a `<role>-only` option. In this way, for example, an Administrator or an Editor (roles higher than Author) cannot read a note for Authors only.

These are all the cases:

Display this text to Editors only:

```text
[private role="editor-only"]Text for Editors only[/private]
```

Display this text to Authors only:

```text
[private role="author-only"]Text for Authors only[/private]
```

Display this text to Contributors only:

```text
[private role="contributor-only"]Text for Contributors only[/private]
```

Display this text to Subscribers only:

```text
[private role="subscriber-only"]Text for Subscribers only[/private]
```

Display this text to Visitors only:

```text
[private role="visitor-only"]Text for Visitors only[/private]
```

#### [recipient] Text only for a specific user or multiple users

Accepted arguments:

* login name of the target user. You can use multiple login names, comma separated.

In the case you want to show a text only to a specific user, assign `none` to `role` and a login name to `recipient`:

```text
[private role="none" recipient="login-name"]Text for a specific user only[/private]
```

Change `login-name` with the correct login name of the target user.

You can use a comma separated list of usernames to target certain users:

```text
[private role="none" recipient="login-name1, login-name2, login-name3"]Text for specific users only[/private]
```

Change `login-name1`, `login-name2`, and `login-name3` with the correct login names of the target users.

#### [custom_role] Display a text portion to a custom role

Accepted arguments:

* the custom role

If you want to show a text only to users of a custom role, use the option `custom_role`.

For example:

```text
[private role="custom" custom_role="designers"]Text for Designers group[/private]
```

### [reverse] Reverse the logic of hiding text

Accepted arguments:

* `1` - Activate the reverse option

If you want to show a text to all users but not to some, activate the option `reverse`, so that users added in the `recipient` option will not read the note.

For example:

`[private role="none" recipient="alice,bob,charlie" reverse=1]We all read this message while Alice, Bob, and Charlie can't read it![/private]`

This shortcode will show the text to all users, excluding Alice, Bob, and Charlie (which cannot read the text).

### [align] Align style

Accepted arguments:

* `left` - Left align the paragraph
* `center` - Center align the paragraph
* `right` - Right align the paragraph
* `justify` - Justify the paragraph

### [alt] Alternate text for excluded users

If you want to show an alternate text in case the reader can't read, you can use:

```text
[private role="author" alt="You have not rights to read this."]Text for authors only[/private]
```

Please, take note that the alternate text, if defined, is always publicly displayed.

The alternate text can contain some HTML tags. The list is:

* `b` or `strong` for bold text;
* `em` or `i` for italic text;
* `a` for links, with `href` and `title` included. For `href` and `title` do not use double quote, but single quote.

For example:

```text
[private role="subscriber" alt="<a href='https://www.example.com/subscribe' title='Subscribe now!'>Subscribe</a> to read this <strong>super powered</strong> text!"]Hidden text.[/private]
```

### [container] The HTML container for the text

Starting from version 2.4, the user can choose the HTML container element for the text.

Accepted arguments:

* `p` - The default value;
* `div` - This element allows you use HTML elements like lists, headings, and more.
* `span` - This element allows you to add private content inline.

Usage:

Wrap the note inside a DIV:

```text
[private container="div"]This is the text[/private]
```

Wrap the note inside a SPAN:

```text
This is my home I bought a year ago [private container="span"](the key is under the doormat)[/private].
```

## Capabilities created by Private Content plugin

These are the capabilities created by this plugin:

* `read_ubn_editor_notes`
* `read_ubn_author_notes`
* `read_ubn_contributor_notes`
* `read_ubn_subscriber_notes`

These capabilities will be removed when the plugin is uninstalled using the usual uninstallation command in the WordPress Dashboard.

## Testing the shortcode

It could be useful to test if the shortcode is working as intended. To do this, you can use a plugin that lets you temporarily switch between accounts. The plugin is [User Switching](https://wordpress.org/plugins/user-switching/).
