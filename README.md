# Silverstripe ecommerce discount coupon module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_discount_coupon.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-ecommerce_discount_coupon)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_discount_coupon/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-ecommerce_discount_coupon/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_discount_coupon/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-ecommerce_discount_coupon?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/ecommerce_discount_coupon/version)](https://packagist.org/packages/sunnysideup/ecommerce_discount_coupon)
[![License](https://poser.pugx.org/sunnysideup/ecommerce_discount_coupon/license)](https://packagist.org/packages/sunnysideup/ecommerce_discount_coupon)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/ecommerce_discount_coupon/d/monthly)](https://packagist.org/packages/sunnysideup/ecommerce_discount_coupon)


## TL;DR

This module adds the "discount coupon" functionality
to e-commerce. This means that at the checkout page
the customer will be asked to enter a discount
coupon number.  On entering a correct number they will
receive a discount.

### Developers

Nicolaas [at] sunnysideup.co.nz  
Jeremy [at] burnbright.co.nz

### Documentation

Please contact author for more details.

Any bug reports and/or feature requests will be
looked at

We are also very happy to provide personalised support
for this module in exchange for a small donation.

### Requirements

see [composer.json](composer.json)

### Project Home

See http://code.google.com/p/silverstripe-ecommerce

### Demo

See http://www.silverstripe-ecommerce.com

### Installation Instructions

1. Find out how to add modules to SS and add module as per usual.

2. Review configs and add entries to app/_config/config.yml
(or similar) as necessary.
In the _config/ folder of this module
you can usually find some examples of config options (if any).

3. Make sure that you add the `DiscountCouponModifier` as a Order Modifier in the 
yml configs: 

```yml
    Order:
      modifiers:
        - DiscountCouponModifier
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/ecommerce_discount_coupon
```

### Configuration



In the `_config` folder you will find the `ecommerce_discount_coupon.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `ecommerce_discount_coupon.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
