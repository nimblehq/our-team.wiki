HTML and CSS are the pillars of web apps and require lots of attention to build a web app with a strong foundation. The following is the standard way we organize, name and develop web apps.

# Overview

## Project Folders Structure
When using a framework such as Ruby on Rails, we need to stick to the standardised and conventional folders structure. But for other frameworks such as Sinatra or Express (Node JS) or when building custom apps from scratch without a framework, we follow this structure:

![Project Folders Structure](https://d1iix9iwi7lpon.cloudfront.net/images/wiki/folder-structure.png)

## Naming conventions

1. File names should be **hyphenated**: `dashboard-layout.html`, `application.css` or `graph.scss`

2. IDs should be **camelcased**: `<header id="dashboardHeader" role="presentation">`

3. Classes should be **hyphenated**: `<header class="dashboard-header" role="presentation">` 

# HTML

# CSS
Our standards are both based on our broad experience building large and complex projects but also on conventions from [SMACSS](https://smacss.com/) and [OOCSS modules](http://oocss.org/module.html).

## Preprocessors
### Why?
Developing CSS without a preprocessor would be really tedious and slow. So we **always** use a preprocessor in all projects. The main advantages are:

* Usage of variables: allows to keep it DRY, better consistency and easier maintenance. It might come by default into a newer version of [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_variables) but for now we need to user a preprocessor.

* Mixins / Functions: encapsulates shared styling attributes into re-usable components.
``` sass
// Add placeholder when no image (user avatar, cover image)
@mixin make-placeholder-bg($size: 72){
  $placeholder-size: 32;
  @if ($size == 32 or $size == 72 or $size == 144 ){
    $placeholder-size: $size;
  }
  background-color: #F0F0F0;
  background-image: image_url('base/placeholder-#{$placeholder-size}x#{$placeholder-size}.jpg');
  background-repeat: no-repeat;
  background-position: center center;
}
``` 
   
### Which one?
As we usually use Ruby on Rails, we tend to stick to [SASS](https://github.com/sass/sass). 

### Hot to compile SASS?

## Folders Structure

![Folders Structure](https://d1iix9iwi7lpon.cloudfront.net/images/wiki/sass-folder-structure.png)

1. The `base` folder strictly contains very global styling and behaviours for core elements such as form elements (`<form>`,`<button>`,`<label>`), typography elements (`<h1>`,`<p>`, `<a>`) and grid elements (`<section>`,`<div>`).

2. Layout files contains the styling and behavior of the bare skeletons of pages. Usually, it should be restricted to the first-level HTML nodes of the page structure:

``` sass
.layout-website {
  body {
    padding: 0;
    background-color: $color-dark-gray;
  }

  header#mainHeader {
    width: 100%;
    height: $main-header-height;
    padding-top: $grid-gutter-width/2;
    padding-bottom: $grid-gutter-width/2;
    position: fixed;
    top: $grid-gutter-width;
    z-index: $zindex-navbar;
    @include transition(top 2s ease-in);
    @include transition(background-color 1s ease);
  }

  #mainContent {
    padding: 80px 0 0;
    background-repeat: no-repeat;
    background-position: center bottom;
  }
}
```

Layouts can also be derived from other layouts:

``` sass
.layout-website.is-homepage {
  #mainContent {
    padding: 0;
  }
}
```

3. Each mixin should be stored in a separate file 

4. Modules are small components / widget that can be used once or that can be shared. They are the core principles of [SMACSS](https://smacss.com/) and [OOCSS modules](http://oocss.org/module.html) and it is better to read from these two sources to have a greater understanding. 

The below example demonstrates some of the core rules we follow:

* Usage of a selector (class or ID) to namespace the module `.homepage-hero`. All code blocks should include this selector to make the code specific to this module only. As a result, the file name is often named after this selector `_homepage-hero.scss`.

* Subclassing `class="homepage-hero homepage-hero-fullscreen"`

* States rule `class="call-to-action is-disabled"` (which is another of subclassing). Note the usage of the state verb `is` to denote a change of state. 

``` sass
.homepage-hero {
  @include hero-container();

  height: 900px;
  background-image: image_url('website/homepage/page-background.jpg');

  @media (min-width: $screen-lg-min) {
    height: 1160px;
  }
}

.homepage-hero.homepage-hero-fullscreen {
  width: 100%;
}

.homepage-hero .call-to-action {
  h2 {
    margin: 0 auto #{$grid-gutter-width*2};
    font-size: 30px;
  }

  .btn {
    padding-left: $grid-gutter-width*2;
    padding-right: $grid-gutter-width*2;
    &:first-child {
      margin-right: $grid-gutter-width;
    }
  }
}

.homepage-hero .call-to-action.is-disabled {
  .btn {
    opacity: 0.5;
  }
}
```

5. Specific rules that can override rules defined in `base` or `modules`  

## Usage of Mixins

Mixins should be used **strictly** as methods and not as way to include a block of rules:

**Good**:
``` sass
// assets/scss/mixin/_card-list-item.scss
@mixin card-list-item($has-title: 'true', $has-sub-title: 'false', $has-round-icon-bg: 'true'){
  margin-bottom: 40px;
  .content::before {
    @if $has-round-icon-bg == 'true' {
      content: "";
      width: 160px;
      height: 160px;
      position: absolute;
      margin-left: 50%;
      transform: translateX(-50%);
      border-radius: 75px;
      background-color: $color-dark-gray-medium;
      z-index: -1;
    }
  }
  ...
}

// assets/scss/module/_selling-point-list.scss
.selling-point-list {
  li {
     @include card-list-item($has-title: 'false', $has-round-icon-bg: 'false');
  }
}
```

**Bad**:
```
// assets/scss/mixin/_fullscreen-height.scss
%fullscreen-height{
  height: 100%;
  body{
    height: 100%;
  }
}

// assets/scss/layout/_admin.scss
.admin-layout {
  @extend %fullscreen-height;
}
```