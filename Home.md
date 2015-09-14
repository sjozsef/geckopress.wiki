# Introduction

GeckoPress is a lightweight but feature rich WordPress theme framework. Basically it's a simple theme built on Bootstrap and optimized for child templates.

## About child themes

You can use the framework as a boilerplate of your project. You can edit GeckoPress directly, but I recommend to create a child theme based on it. More about child themes at WordPress Codex: <https://codex.wordpress.org/Child_Themes>

## About YAML

YAML is a human friendly data serialization standard for all programming languages. GeckoPress uses the Spyc library to load YAML files as associative arrays. 

A YAML file looks like this:

    blog-thumbnail:
        width: 625
        height: 351
        crop: true

This YAML file processed with Spyc gives an array:

    $data = ['blog-thumbnail' => 
        ['width' => 625, 'height' => 351, crop => true]]; 

And using these data, GeckoPress will automatically adds an image size named 'blog-thumbnail' with size 625x351, cropped. 

More about YAML: <http://yaml.org/>
Spyc: <https://github.com/mustangostang/spyc>

## About Twitter Bootstrap

GeckoPress uses BootStrap as CSS framework. It's the most popular HTML, CSS, and JS framework for developing responsive, mobile first projects on the web. 

More about Bootstrap: <http://getbootstrap.com/>

## Supported plugins

GeckoPress supports a lot of commonly used plugins. 

### PolyLang

PolyLang is a MultiLanguage plugin like WPML. GeckoPress can add a language switcher to the navigation if PolyLang is installed and configured.

### MetaSlider and RevSlider

GeckoPress uses these two optionally plugin for displaying sliders. 

### Page Builder by SiteOrigin, SiteOrigin Widgets Bundle & Ultimate Add-ons for SiteOrigin

GeckoPress has some default formatting for SiteOrigin Page Builder widgets. 

### Contact Form 7

GeckoPress has a SiteOrigin Page Builder widget for Contact Form 7 to easily add your contact forms.

## Coding Standards

See WordPress Codex: https://codex.wordpress.org/WordPress_Coding_Standards
We using WPCF for validating PHP code: https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards