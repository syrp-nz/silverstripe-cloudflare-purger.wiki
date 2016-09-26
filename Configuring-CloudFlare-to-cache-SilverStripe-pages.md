This article explains how to configure SilverStripe and Cloudflare so your web pages are cached properly. It doesn't assume you are using the silverstripe-cloudflare-purger plugin.

# Security Warning: Do NOT cache user data!
This goes without saying, but user data should not be cached. If you tell CloudFlare to cache a page with data from a specific user, other visitors to the site will be able to see that information.

Make sure you read this article thoroughly and understand what you are doing. 

# What's the problem?
Out of the box, CloudFlare will only cache your static assets (e.g.: images, css, JS) and not your web pages. This is to avoid accidentally caching dynamic content and breaking the site for visitors to the site.

# Step 1 - Configure SilverStripe to output the `Cache-Control` header
Web servers can tell browsers to cache content for a specific amount of time using the `Cache-Control` HTTP header. Content delivery networks like CloudFlare will use this header as well to decide if a request should be cached.

The `HTTP::set_cache_age()` method can be used to tell SilverStripe what value to output for the `Cache-Control` header.

A good place to define this header is on the `init()` method of your default Page Controller. That way it will apply to your entire site.

```php
public function init() {
    parent::init();

    # On some occasion, you don't want to cache some content.
    if (
        Director::isDev() || # The site is in Dev mode
        Permission::check('CMS_ACCESS_CMSMain') || # The user is logged in and as access to the back end
        Permission::check('VIEW_DRAFT_CONTENT') # The user is logged in and can view draft content
    ) {
        # Don't this request
        HTTP::set_cache_age(0);
    } else {
        # Cache this request for a day (60 sec * 60 min * 24 hours)
        HTTP::set_cache_age(86400);        
    }
}
```

## What about dynamic pages?

SilverStripe is actually pretty smart about this. If your controller outputs a SilverStripe Form object, SilverStripe will automatically set your Cache-Control header to disallow caching. This means you don't have to worry about your login form or your contact form getting cached.

The same thing goes for the back end of your website.

If your page is dynamic in some other way, you'll want to make a call to `HTTP::set_cache_age(0)` to disallow caching.

Note that if your site has some dynamic feature that is common to all pages (e.g.: Displaying the name of the currently logged-in user in the site header) you have a problem as each page will need to be different for each visitor. You either have to forgo content caching altogether or use a separate AJAX call to load the parts of the page that are dynamic (another article for another day).


# Step 2 - Configuring CloudFlare to cache web pages as well.

Once your site outputs the correct Cache-Control header for each page, you can configure CloudFlare to be more aggressive when caching your web content by setting up specific page rule.

[CloudFlare Support - How do I cache static HTML?](https://support.cloudflare.com/hc/en-us/articles/200172256-How-do-I-cache-static-HTML-)

The free version of CloudFlare only allows you to use 3 page rules. If your site has many dynamic sections and you want to explicitly disallow CloudFlare from caching them, it's probably worthwhile upgrading to the paid version.