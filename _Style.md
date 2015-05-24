@charset "utf-8";
/* CSS Document */

body {background:#fff;margin: 0; padding: 0; display: inline-block; width: 100%; color: #000; font: 14px 'PT Sans', sans-serif;}
#Body, #Body * {font-family:pt sans !important;}
a, p, strong, ul, h1, h2, h3, h4, h5, h6{ margin: 0; padding: 0; }
h1{ font-size: 24px;}
h3{ font-size: 18px;}
h4{ font-size: 16px;}
li{ list-style: none; }
a:focus, input:focus{ outline: none; }
a:hover{ text-decoration: none; }
.pagewidth{display:none;}
.wrappage{background:#fff;}
.pagewidth .container{ width: 1140px; }


/***************************** Begin top-container ***************************/
.top-container{display: inline-block; width: 100%;min-height:30px;}
.top-container .container{background:#F1F1F1;padding:0px 10px;}
.top-container .welcome {float:right;color:#0071BF;font-size:14px;line-height:30px;font-family: 'PT Sans', sans-serif;}
.top-content{display: inline-block; width: 100%;}
.logo-top{ float: left;}
.wrappage .logo-content{ display: none; }
.top-content .free-shipping{ float: left; font-family: scada; font-weight: 400; font-size: 12px; text-transform: uppercase; color: #FFF; line-height: 40px; }
.search-container{ float: right;width:285px;margin:10px 0 0;background:#fff;}
.search-container .search-title{display:inline-block;width:100%;}
.search-container .search-title label{color:#fff;float:left;font-size:20px;font-weight:bold;}
.search-content{ display: inline-block; width: 100%; height:30px;}
.search-content .v4sbox{width: 75.5%; float:left; padding:0 0 0 10px; border: 0 !important;height:30px;font-family: pt sans; font-size: 14px; font-weight: normal;text-transform:uppercase;color: #222;
	-webkit-box-shadow: 0 0px 0px 0px rgba(0, 0, 0, 0);
	-moz-box-shadow:0 0px 0px 0px rgba(0, 0, 0, 0);
	box-shadow:0;
}
.search-content .v4sbox:focus{outline:0 !important;box-shadow:none !important;}
.search-content .v5sbox{ background:url(../images/samsung-icon-search.png) center no-repeat;border:0;width: 35px; height: 30px;padding:0; float: right;text-indent:-9999px;display:inline-block;}
/***************************** End top-container ***************************/

/***************************** Begin Header Container ***************************/
.header-container{display: inline-block; width: 100%;}
.header-container .container {background:#F1F1F1;padding:0;} 
.header-container .header-top {display:inline-block;width:100%;background:#0057A4;padding:0px 10px;} 
.header-container .header-top .header-link {float:left;margin-left:20px;} 
.header-container .header-top .header-link ul li{display:inline-block;float:left;} 
.header-container .header-top .header-link ul li a{color:#fff;font-size:14px;font-family:pt sans;text-transform:uppercase;line-height:50px;padding:0px 20px;display:inline-block;} 
.header-container .header-top .header-link ul li a:hover{color:#222;background:#B8D8EE;} 
.header-container .header-top .header-link ul li a.active{color:#222;background:#B8D8EE;} 
.wrappage .header-content{ display: inline-block; width: 100%; position: relative; }
.header-content .logo{margin:14px 0 0 20px;text-align:center;float:left;}
.wrappage .header-content .menu-mobile{ display: none; }
.header-container .container{ position: relative;}
.pagewidth.intro-page .header-content { display: inline-block; width: 100%; position: relative; }
.pagewidth.intro-page .header-content .header { display: inline-block; width: 100%; position: absolute; z-index: 1001; top: 100%; margin: 12px 0 0; }
.header-container .logo-content{ float: left;}
.header-container .header-bottom {padding:0px;}
/***************************** End Header Container ***************************/

/***************************** Begin Menu Container ***************************/
.menu-content{display:inline-block;width:100%;min-height:50px;}
.menu-content .icon-menu{display:none;}
.menu-content .menu-all{margin-left:30px;float:left;color:#0689D8;font-size:22px;font-family:pt sans;text-transform:uppercase;font-weight:700;line-height:50px;}
.menu-content .menu-all.shop-mobile{display:none;}
.pagewidth.intro-page .menu-content{margin:0; padding: 0; }
.wrappage  .menu-content .category-top{ font-weight: 600; color: #363636; display: none; text-transform: uppercase; }
.menu-content ul.menu { display: inline-block;float:left;margin:0 0 0 125px;}
.menu-content ul.menu li{ display: inline-block;float:left;margin-right:0px;}
.menu-content ul.menu li.cat-1{ display:none;}
.menu-content ul.menu li.home a{display:inline-block;text-indent:-9999px;background:url(../images/peterkensington-icon-home.png) no-repeat center;width:15px;padding:0;}
.menu-content ul.menu li.shop-all a{background:url(../images/peterkensington-icon-all-product.png) no-repeat top 53% right 10px;padding-right:20px;}
.menu-content ul.menu li a{font-size:14px;color:#0071BF;font-family:pt sans;font-weight:400;line-height:50px;display:block;padding:0px 20px;} 
.menu-content ul.menu li a:hover{color:#9CC3E5;} 
.menu-content ul.menu li a.active{background:#C6427E;color:#9CC3E5;} 
.menu-content a.favourite {float:right;font-size:14px;color:#444;font-weight:400;font-family: 'Varela', sans-serif;line-height:58px;background:url(../images/peterkensington-icon-favourite.png) left center no-repeat;padding-left:20px;}
/***************************** End Menu Container ***************************/

/***************************** End slidershow-container ***************************/
.slider-show-container{ display:none; width: 100%; }
.pagewidth.intro-page .slider-show-container{ display: inline-block; width: 100%;margin-top:0px;}
.slidershow-content{ display: inline-block; width: 100%;}
.slidershow-content img {max-height:445px; width: 100%;}
.carousel-indicators{margin:0px auto;left:46%;width:auto;padding:0;bottom:15px;}
.carousel-indicators li{background:url(../images/samsung-icon-dot.png) no-repeat;cursor:pointer;margin-right:3px;width:22px;height:22px;display:inline-block;border:none;border-radius:0;}
.carousel-indicators li:hover{background:url(../images/samsung-icon-dot-active.png) no-repeat;border:none;border-radius:0;}
.carousel-indicators li.active{background:url(../images/samsung-icon-dot-active.png) no-repeat;border:none;border-radius:0;}
.carousel-control{ background-color: transparent; background-repeat: no-repeat; background-position: left center; width: 36px; height: 62px; opacity: 1;top: 50%; margin-top: -13px;position: absolute; }
.carousel-control.left  {background-image: url("../images/samsung-icon-banner-next.png") ;left:94% !important; outline: none;}
.carousel-control.right  {background-image: url("../images/samsung-icon-banner-prev.png");  margin-left: 0; left: 30px !important;  outline: none;}
/***************************** End slidershow-container ***************************/
.promotion {background:#0084C9;min-height:70px;}
.promotion h2{font-size:14px;color:#fff;font-family:pt sans;text-transform:uppercase;line-height:70px;display:inline-block;padding-left:80px;}
.promotion h2 a{color:#fff !important;}
.promotion .promotion-delivery{float:left;width:50%;text-align:center;}
.promotion .promotion-delivery h2{background:url(../images/samsung-icon-promotion-delivery.png) left center no-repeat;}
.promotion .promotion-day{float:right;width:50%;text-align:center;}
.promotion .promotion-day h2{background:url(../images/samsung-icon-promotion-day.png) left center no-repeat;}
/***************************** Begin badges-container ***************************/
.badges-container {}
.badges-container .badges-content{min-height:75px;}
.badges-container .badges-content h2{letter-spacing:1px;font-size:18px;font-stretch:condensed;font-family: "Arial Narrow", Arial, sans-serif;font-weight:normal;line-height:75px;text-transform:uppercase;}
.badges-container .badges-content .new-style{background:#B7ECE6;float:left;width:50%;text-align:center;}
.badges-container .badges-content .new-style h2{color:#000;line-height:73px;}
.badges-container .badges-content .new-style h2 a{text-decoration:none;color:#000;}
.badges-container .badges-content .new-style h2 span{font-size:14px;text-transform:lowercase;}
.badges-container .badges-content .express-shipping{background:#000000;float:right;width:50%;text-align:center;}
.badges-container .badges-content .express-shipping h2{color:#fff;}
.badges-container .badges-content .express-shipping h2 a{text-decoration:none;color:#fff;}
.badges-container .badges-content .express-shipping h2 span{background:url(../images/stfrock-icon-shipping.png) left center no-repeat;padding-left:37px;margin-left:18px;}
/***************************** End badges-container ***************************/
/***************************** Begin intro container ***************************/

.intro-container{ display: inline-block; width: 100%; }
.intro-container .container{padding:0;}
.brands-container{ display: inline-block; width: 100%;}
.brands{ display: inline-block; width: 100%; margin: 32px 0;}
.brands ul{ display: inline-block; width: 100%; }
.brands ul li{ float: left; display: inline; margin: 0 14px; }
.brands ul li img{ display: inline-block; width: 64px;}
.main-container, .product-intro-container, .product-intro-container .product-intro-content, .product-intro-container .product-intro-content ul{ display: inline-block; width: 100%; }
.category-banner{ display: inline-block; width: 100%;background:none;margin-top:0px;}
.category-banner .category-banner-title{background:#FCFCFC;padding:35px 0 20px;}
.category-banner .category-banner-title h2{font-size:28px;color:#222;padding-left:30px;font-family:pt sans;}
.category-banner .bx-wrapper{position:relative;}
.category-banner .bx-controls-direction a{position:absolute;display:inline-block;text-indent:-9999px;width:35px;height:50px;top:50%;margin-top:-25px;}
.category-banner .bx-controls-direction a.bx-prev{background:url(../images/stfrock-icon-prev-banner.png) no-repeat;right:0;}
.category-banner .bx-controls-direction a.bx-next{background:url(../images/stfrock-icon-next-banner.png) no-repeat;right:left;}
.category-banner ul li{ float: left;width:50%;}
.category-banner ul li.three{ margin-right: 0; }
.category-banner ul li img{ display: inline-block;}
.favourite-brand {margin-top:50px;border-top:1px solid #CCCCCC;text-align:center;}

.bock-feature-product{ display: inline-block; width: 100%; margin:0; }
.best-product-container {margin-top:25px;}
.wrappage .best-product-container {margin-top:45px;border-bottom:1px solid #ddd;padding-bottom:30px;}
.best-product-container .block-title {border-top:1px solid #E6E6E6;}
.bock-feature-product .block-title{background:#FCFCFC;display:inline-block;width:100%;padding:35px 0 20px;border-bottom:1px solid #E6E6E6;margin-bottom:30px;}
.bock-feature-product .block-title h2{font-family:pt sans;font-size:28px;color:#222;padding-left:30px;}
.title-product {display:inline-block;width:100%;text-align:left;border-bottom:1px solid #D7D7D7;margin-bottom:20px;}
h4.title-feture-product{padding-bottom:7px;font-size:12px; font-weight:bold; color: #333;display: inline-block}
.feature-product-content{ display: inline-block; width: 100%; padding:0; position: relative; }
.feature-product-content li{text-align:center;}
.feature-product-content .bx-controls-direction a{background: url(../images/samsung-slider.png) no-repeat center center;float: left; width: 28px; height: 49px;top:50%;margin-top:-14px; text-align: center; text-indent: -9999px; position: absolute; bottom: 100%;}
.feature-product-content .bx-controls-direction a:hover{background: url(../images/samsung-slider-active.png) no-repeat center center;}
.feature-product-content .bx-controls-direction a.bx-next{ left: 0;background-position: 0px 0px;}
.feature-product-content .bx-controls-direction a.bx-next:hover{ left: 0;background-position: 0px 0px;}
.feature-product-content .bx-controls-direction a.bx-prev{ background-position: 0px -59px; right: 0;}
.feature-product-content .bx-controls-direction a.bx-prev:hover{ background-position: 0px -59px; right: 0;}
.bxslider-feature-product .product-item .product-image{ text-align: center;}
.bxslider-feature-product .product-item .product-image img{ display: inline-block; width: 140px;height:140px;}
.bxslider-feature-product .product-item .product-name{ margin: 35px 0 5px;padding:0px 15px;}
.pagewidth .bxslider-feature-product .product-item .product-name{ margin: 35px 0 5px;padding:0px;}
.wrappage .bxslider-feature-product .product-item .product-name{ margin: 55px 0 5px;padding:0px 15px;}
.bxslider-feature-product .product-item .product-name a{font-size: 16px ;font-family:pt sans;line-height:20px;font-weight: 400; color: #222; text-transform: capitalize;overflow: hidden; display: inline-block; }
.bxslider-feature-product .product-item .product-name a:hover{}
.bxslider-feature-product .product-item .product-price{font-size: 16px ;font-family:pt sans;font-weight: normal; color:#767676;  }
.bxslider-feature-product .product-item .buy-now{margin:20px 0 0;text-align:center;display:inline-block !important;}
.bxslider-feature-product .product-item .buy-now a{width:135px;line-height:37px;background:#1428A0;color:#fff;display:inline-block;font-family:pt sans;font-size:16px;font-weight:bold;text-transform:uppercase;}
.bxslider-feature-product .product-item .buy-now a:hover{background:#666666;}
.bxslider-feature-product .product-item .more-detail{line-height:33px;color:#333;font-size:14px;text-transform:uppercase;display:inline-block;border:1px solid #333;padding:0px 15px;margin-top:15px;}
/***************************** End intro container ***************************/

.notice-page {background:#F1F2F4;border-top:1px solid #E6E6E6;display:inline-block;width:100%;padding:20px 30px 25px;margin:25px 0 0;}
.notice-page .notice-bottom{display:none;}
.notice-page.active  .notice-bottom{display:block;}
.notice-page .less {display:none;}
.notice-page .more {display:inline-block;}
.notice-page.active{overflow:auto;height:auto;}
.notice-page.active .more{display:none;}
.notice-page.active .less{display:inline-block;}
.notice-page p{font-family:pt sans;font-size:12px;font-weight:normal;color:#222;margin-bottom:10px;}
.notice-page p strong{font-family:pt sans;font-size:12px;font-weight:bold;color:#222;}
.notice-page p a{color:#0084C9;}
.notice-page p a:hover{color:#666666;}

/***************************** Begin subpage-container ***************************/
.subpage-container{ float: left; width: 850px; margin: 24px 0 0  8px; font-family: arial;font-stretch:normal; font-weight: 400; color: #000; font-size: 14px; line-height: 24px;}
h2.title-subpage{font-family: pt sans; font-weight: 400; font-size: 30px; text-transform: uppercase; color: #000; margin: 0 0 20px;text-align:left;}
.subpage-content { display: inline-block; width: 100%;}
.subpage-content .banner-about{margin-bottom:25px;}
.subpage-content p.note{max-width:555px;font-weight:bold;margin:0px auto;padding:20px;background:#F2F2F2;text-align:center;}
.subpage-content p i {color:#999;font-style:italic;}
.subpage-content p a {font-weight:bold;}
.subpage-content h1{font-family: pt sans; font-weight: 400; font-size: 30px; text-transform: uppercase; color: #000; margin: 0 0 20px;  }
.subpage-content h2{font-family: pt sans; font-weight: 400; font-size: 24px; text-transform: uppercase; color: #000; margin: 0 0 20px;  }
.subpage-content h3 {font-family: pt sans; font-weight: 400; font-size: 20px; text-transform: uppercase;color: #000; margin: 0 0 20px; }
.subpage-content h4 {font-family: pt sans; font-weight: 400; font-size: 16px; text-transform: uppercase;color: #000; margin: 0 0 5px; }
.subpage-content .content-text { display: inline-block; width: 100%; margin: 0 0 18px; }
.content-text p{color:#000;font-size:14px;font-family:pt sans;}
.subpage-content .content-text  span.gray{ color: #999999; }
.subpage-content .contact-care {display:inline-block;width:100%;margin-bottom:20px;margin-top:15px;}
.subpage-content .contact-care h2{background:url(../images/peterkensington-icon-contact.png) top center no-repeat;padding-top:120px;max-width:375px;margin:0px auto;font-size:42px;color:#111;font-weight:bold;text-transform:uppercase;}
.subpage-content .contact-phone{margin-bottom:17px;background:url(../images/peterkensington-icon-contact-phone.png) left center no-repeat;min-height:83px;padding-left:115px;}
.subpage-content .contact-phone p{padding-top:18px;}
.subpage-content .contact-phone p span {font-family:varela;font-size:16px;font-weight:600;}
.subpage-content .contact-message{background:url(../images/peterkensington-icon-contact-message.png) left center no-repeat;min-height:83px;padding-left:115px;}
.subpage-content .contact-message p {padding-top:18px;}
.subpage-content .contact-message p a{color:#0084C9;font-weight:normal;}
.subpage-content .postage{display:inline-block;width:100%;margin:15px 0px;}
.subpage-content .postage h2{max-width:130px;margin:0px auto;padding-bottom:75px;color:#222;font-size:26px;font-weight:bold;text-transform:uppercase;background:url(../images/peterkensington-icon-postage.png) bottom center no-repeat;}
.subpage-content .returns-title {display:inline-block;width:100%;margin:15px 0px;}
.subpage-content .returns-title h2{max-width:240px;margin:0px auto;padding-bottom:60px;color:#222;font-size:26px;font-weight:bold;text-transform:uppercase;background:url(../images/returnpolicy.png) bottom center no-repeat;}
.subpage-content .content-text  a{color:#0084C9;font-weight:normal;}
.subpage-content table {width:100%;margin:0 0 30px;}
.subpage-content table.returns{width:500px;}
.subpage-content table.returns tr td {text-align:left;}
.subpage-content table tr:nth-child(2n+1){background:#E9E9E9;}
.subpage-content table tr:first-child td { padding: 10px 15px;}
.subpage-content table tr td { padding: 3px 15px;font-size:16px;color:#111;text-align:center;}
.subpage-content table tr td:first-child{text-align:left;}
.subpage-content table tr th {padding: 9px 15px; }
.subpage-content ul li{ background: url(../images/samsung-icon-subpage-li.png) no-repeat left 14px;color:#000;font-size:14px;font-family:pt sans;line-height:30px;padding: 0 0 0 15px; display: inline-block; width: 100%;}
.subpage-content ol {padding:0;}
.subpage-content ol li{list-style:inside decimal;color:#000;font-size:14px;font-family:pt sans;line-height:30px;}
.subpage-content a{font-weight: 400; color: #0084C9; }
.subpage-content a:hover{color:#666666;}
.subpage-content a.site{font-weight: bold;}
.subpage-content a.phone{ text-decoration: none; cursor: none; color: #333 !important;}
.subpage-content .content-text .content-q, .subpage-content .content-text .content-a{ display: inline-block; width: 100%;}
.subpage-content .content-text .content-q{ margin: 0 0 5px;}
.subpage-content .content-text .icon-faqs{ float: left; font-family: pt sans !important; font-size: 20px; width: 20px; color: #29b6e4; font-weight: 700;}
.subpage-content .content-text .content-q p, .subpage-content .content-text .content-a-text{ float: left; width: 830px; font-family: pt sans !important; }
/***************************** End subpage-container ***************************/

/***************************** Begin main-bottom-container ***************************/

.pagewidth .col-left{ float: left; margin: 24px 0 0 0; width: 270px;padding:10px 0px 25px;}
h4.category-title{padding:0px;display: inline-block;line-height: 32px;font-weight: normal; font-size: 28px; color: #000;font-family:pt sans; text-align: left;width:100%;margin-bottom:15px;}

.wrappage .list-container{ display: inline-block; width: 100%; padding: 45px 0 0; }
.wrappage .list-container .container{padding:0;}
.wrappage .list-container .list-content-top{padding:0px 30px;}
.wrappage .list-container .list-content, .wrappage .list-content-top{ display: inline-block; width: 100%; }
.wrappage .product-img-box{ display: inline-block; width: 100%; }
.wrappage .product-img-box .hover-zoom{background:#F8F8F8;display: inline-block; width: 100%;border:1px solid #EAEAEA;border-top:0;min-height:39px;}
.wrappage .product-img-box .hover-zoom span{float:left;background:url(../images/peterkensington-icon-zoom.png) left center no-repeat;line-height:39px;font-size:12px;color:#777;padding-left:25px;margin-left:15px;}
.wrappage #image-view{ display: inline-block;width:100%;text-align:center;}
.wrappage #image{ display: inline-block; width: 255px;  }
.wrappage .product-thumb{ display: inline-block; max-width:340px;margin:45px 0 0 102px;text-align:center;}
.wrappage .product-thumb ul{ margin:0;}
.wrappage .product-thumb ul li{margin: 0 10px 10px 0;float:left;display:inline-block;min-height:58px;}
.wrappage .product-thumb ul li a{border-bottom:2px solid transparent;display:inline-block;}
.wrappage .product-thumb ul li.last{ margin-right: 0; }
.wrappage .product-thumb ul li img{display: inline-block; width: 56px;border: 1px solid #ccc;}
.wrappage .product-thumb ul li.active img, .wrappage .product-thumb ul li:hover img{border-bottom:0; }
.wrappage .product-thumb ul li.active a, .wrappage .product-thumb ul li:hover a{border-bottom:2px solid #0057A4;; }
.wrappage .product-shop-container{ display: inline-block; width: 100%;background:#f1f1f1;border:1px solid #ddd;padding:20px 25px;}
.wrappage .product-shop-container-top{ display: inline-block; width: 100%; }
.wrappage .product-shop-container-top .worldwide-exclusi{ display: inline-block; width: 100%; text-align: left;}
.wrappage .product-shop-container-top .worldwide-exclusi span{ background: #818181; display: inline-block; width: 155px; height: 28px; text-align: center; line-height: 28px; font-family: scada; font-size: 14px; font-weight: 400; text-transform: uppercase; color: #ffffff; }
.wrappage .product-shop-container-top h1.product-shop-name{font-weight: 400; font-size: 28px; color: #222;line-height: 36px; margin:0;font-family:pt sans; }
.wrappage .product-shop-container-top  .product-code {margin-top:20px;color:#333333;font-size:12px;}
.wrappage .product-shop-container-top  .product-code span{font-weight:bold;}
.wrappage .product-shop-container-top  .product-status {margin-top:20px;margin-bottom:5px;font-family:pt sans;font-size:16px;color:#222;}
.wrappage .product-shop-container-top .price-action-container{padding:20px 0px 15px;border-top:1px solid #D7D7D7;border-bottom:1px solid #D7D7D7;display: inline-block; width: 100%; margin: 35px 0 0;}

.wrappage .price-container p {display:inline-block;font-size:18px;font-weight:bold;color:#222;}
.wrappage .price-container p.price-old{font-size:16px;text-decoration:line-through;font-weight:normal;margin-left:10px;}
.wrappage .bnt-container{margin:25px 0 0;display:inline-block;width:100%;}
.wrappage .bnt-container .btn-cart{float:left;}
.wrappage .bnt-container .btn-cart a{display:inline-block;font-weight:bold;text-align:center;width:205px;line-height:58px;background:#1428A0;color:#fff;font-size:18px;text-transform:uppercase;font-family:pt sans;}
.wrappage .bnt-container .btn-cart a:hover{background:#666;}
.wrappage .bnt-container  .btn-watchlist {float:left;margin-left:40px;}
.wrappage .bnt-container  .btn-watchlist a {font-size:16px;font-family:pt sans;text-decoration:underline;color:#222;line-height:58px;}

.wrappage .product-delivery {margin:29px 0 0;background:url(../images/samsung-icon-delivery.png) left center no-repeat;display:inline-block;min-height:55px;padding-left:65px;}
.wrappage .product-delivery h2{font-size:14px;color:#222;font-family:pt sans;text-transform:uppercase;max-width:100px;}

.product-description {margin-top:50px;}
.product-description .description-title{font-size:14px;font-weight:bold;font-stretch:normal;border-bottom:1px solid #000;text-transform:uppercase;padding-bottom:8px;margin-bottom:25px;}
.product-description .description-content p{font-size:14px;font-weight:normal;font-stretch:normal;line-height:20px;margin-bottom:20px;}

.wrappage .btn-item-container{display: inline-block; width: 100%; margin-top: 9px; }
.wrappage .btn-item-container a{ float: left; color: #666666; font-weight: 600; padding-left: 25px;line-height:20px;}
.wrappage .btn-item-container a.btn-item-left{ background: url("../images/target-icon-tell-a-friend.png") no-repeat left center; margin-right: 70px;  }
.wrappage .btn-item-container a.btn-item-right{ background: url("../images/target-icon-ask-question.png") no-repeat left center; float: left; }
.wrappage .product-shop-container .product-view-name-sku{ display: inline-block; width: 100%; }
.wrappage .product-detail-content h1{ font-weight: 600; }
.wrappage .product-detail-content .sku{ color: #666666; font-family: 'Source Sans Pro', sans-serif; line-height: 14px; margin-top: 7px; font-size:16px;}
.wrappage .product-shop-container .price-btnbuynow-container{ display: inline-block; width: 100%; margin-top: 20px; }
.wrappage .product-shop-container .price-btnbuynow-container  .price-content, .wrappage .product-shop-container .price-btnbuynow-container  .btn-content{ float: left; width: 50%; }
.wrappage .product-shop-container .price-btnbuynow-container  .price-content .price{ font-size: 28px; color: #000000; font-family: 'Source Sans Pro', sans-serif; font-weight: 600; line-height: 28px;}
.wrappage .product-shop-container .price-btnbuynow-container  .price-content .price-old{ font-size: 16px; font-family: 'Source Sans Pro', sans-serif; font-weight: 600; line-height: 16px; margin-top: 5px;}
.wrappage .product-shop-container .price-btnbuynow-container .btn-content a{ display: inline-block; width: 100%; color: #333; }
.wrappage .product-shop-container .price-btnbuynow-container .btn-content .btn-buy-now{ background: #84bc3b; display: inline-block; width: 126px; height: 31px; font-size: 16px; font-weight: 600; color: #FFF; -webkit-border-radius: 3px; -moz-border-radius: 3px; border-radius: 3px; line-height: 31px; padding: 0 8px; }
.wrappage .product-shop-container .price-btnbuynow-container .btn-content .btn-buy-now:hover{ background: #5B8229; }
.wrappage .product-shop-container .price-btnbuynow-container .btn-content .add-to-watchlist{ line-height: 16px; margin-top: 5px; font-weight: 600;}
.wrappage .product-shop-container .price-btnbuynow-container .btn-content .add-to-watchlist:hover{ color: #ab0000; }
.wrappage .product-shop-container .price-btnbuynow-container .btn-content .btn-buy-now span{ background: url("../images/target-icon-buy-now.png") no-repeat left center; display: inline-block; padding-left: 34px; }
.wrappage .product-shop-container .note{ background: url("../images/target-icon-note.png") no-repeat left top; padding-left: 28px;font-size:14px; display: inline-block; width: 100%; font-weight: 600; line-height: 20px; margin-top: 14px; color: #ba0000;  font-family: raleway;}


.wrappage .tab-container{ display: inline-block; width: 100%;margin-top:45px;}
.wrappage  #tabs{ display: inline-block; width: 100%; }
.wrappage  #tabs  a:hover{ text-decoration: none; }
.wrappage  #tabs  .tab-link {min-height:80px;background:#E1E3E5;position:relative;}
.wrappage  #tabs ul.ui-tabs-nav{ margin: 0; padding:0 0 0 30px; display: inline-block; width: 100%;position:absolute;bottom:0;}
.wrappage  #tabs  ul.ui-tabs-nav li{display: inline-block; font-weight: bold; color: #242424; float: left; padding-right: 37px;line-height:11px;margin-left:10px;line-height:34px;}
.wrappage  #tabs  ul.ui-tabs-nav li.ui-tabs-active{}
.wrappage  #tabs  ul.ui-tabs-nav li.first{margin:0;}
.wrappage  #tabs  ul.ui-tabs-nav li.last{ display: inline-block; margin-right: 0;background:none;}
.wrappage  #tabs  ul.ui-tabs-nav li a{padding-bottom:5px;display: inline-block; font-weight: bold; color: #222;font-size: 18px;font-family:pt sans;text-transform:uppercase;}
.wrappage  #tabs  ul.ui-tabs-nav li a:hover{}
.wrappage  #tabs  ul.ui-tabs-nav li a:hover{border-bottom:2px solid #2074DC;}
.wrappage  #tabs  ul.ui-tabs-nav li.ui-tabs-active a{border-bottom:2px solid #2074DC;}
.wrappage  #tabs  ul.ui-tabs-nav li a:focus{ text-decoration: none; }
.wrappage  #tabs  .tab-content{display: inline-block; width: 100%;margin:30px 0 0;padding:0px; line-height: 24px; font-family: pt sans; font-size: 14px; font-weight: 400; color: #222; }
.wrappage  #tabs  .tab-content h2.tab-title {padding-left:30px;margin-bottom:30px;}
.wrappage  #tabs  .tab-content .subpage-container{padding:0px 30px;width: 100%; display: inline-block; margin: 0; }
.wrappage  #tabs  .tab-content .subpage-container h2{padding:0px;margin-bottom:30px;font-size:28px;text-transform:capitalize;}
.wrappage  #tabs  .tab-content .description-note{background:#FCFCFC;border-top:1px solid #ddd;width: 100%; display:none;padding:10px 30px 15px;}
.wrappage  #tabs  .tab-content .subpage-container .content-text{margin:0 0 15px; }
.wrappage  #tabs  .tab-content .description-container p{font-size:14px;color:#222;line-height:20px;margin:0 0 15px 0;font-family:pt sans;}
.wrappage  #tabs  .tab-content .description-container p.bold{margin:0;}
.wrappage  #tabs  .tab-content .description-container ul{margin-bottom:30px;}
.wrappage  #tabs  .tab-content ul {list-style:inside disc;}
.wrappage  #tabs  .tab-content ul li{list-style:inside disc;font-size:12px;}
.wrappage  #tabs  .tab-content .text-container{ display: inline-block; width: 100%; margin-bottom: 15px; }
.wrappage  #tabs  .tab-content .text-container .text-title{ display: inline-block; width: 100%; margin-bottom: 13px; font-weight: 600; }
.wrappage  #tabs  .tab-content .text-content  { display: inline-block; width: 100%; }
.wrappage  #tabs  .tab-content .text-content ul { background: none; border: 0; padding: 0; display: inline-block; height: auto;}
.wrappage  #tabs  .tab-content .text-content ul li{ display: inline-block; width: 100%; margin-bottom: 11px;  }
.wrappage  #tabs  .tab-content .text-content ul li.last{ display: inline-block; width: 100%; margin-bottom: 0px;  }

.wrappage .list-content-center{ display: inline-block; width: 100%;}
.wrappage .list-content-center .free-delivery{ display: inline-block; width: 100%; text-align: center; background: #f7f7f7; margin: 35px 0 0; }
.wrappage .list-content-center .free-delivery h4{ background:  url(../images/cultureking-icon-free-delivery.png) no-repeat left center; display: inline-block; font-family: oswald; font-size: 16px; font-weight: 400; text-transform: uppercase; color: #818181; padding: 20px 0 20px 58px; }   

.wrappage .product-detail-container{ display: inline-block; width: 100%; margin: 30px 0 0; }
.wrappage .image-product-detail{ display: inline-block; width: 100%; border: 1px solid #efefef; }
.wrappage .image-product-detail img{ display: inline-block; max-width: 100%; }
.wrappage .product-detail-container-right{ display: inline-block; width: 100%; }
.wrappage .product-detail-text{ display: inline-block; width: 100%; font-family: scada; font-size: 14px; font-weight: 400; }
.wrappage .product-detail-container-right h4.category-title{ line-height: 16px; padding: 0 0  18px;}
.wrappage .product-detail-text .product-detail-content-text{ display: inline-block; width: 100%; color: #818181; padding: 15px 0 0; }
.wrappage .product-detail-text .product-detail-content-text ol{ padding: 0; margin: 0 0 0 12px; }
.wrappage .product-detail-text .product-detail-content-text ol li{ list-style: inherit; margin-bottom: 10px; }
.wrappage .product-detail-text .product-detail-content-text ol li:last-child{ margin-bottom: 0; }
.wrappage .product-detail-container-right .size-guide{ display: inline-block; width: 100%; color: #000000; font-family: scada; font-size: 14px; font-weight: 400; margin: 35px 0 0; }
.wrappage .product-detail-container-right .size-guide-content-text{ display: inline-block; width: 100%; color: #000000; padding: 15px 0 0; }
.wrappage .product-detail-container-right .size-guide-content-text table{ width: 100%; border: 1px solid #d6d6d6;  }
.wrappage .product-detail-container-right .size-guide-content-text table tr{ padding: 15px 0; }
.wrappage .product-detail-container-right .size-guide-content-text table tr th{ padding: 9px 15px; border: 1px solid #d6d6d6; }
.wrappage .product-detail-container-right .size-guide-content-text table tr td{ padding: 9px 15px;  border: 1px solid #d6d6d6; font-family: ubuntu; font-size: 14px; font-weight: 400; color: #000; }
.wrappage .product-detail-container-right .size-guide-content-text table tr td:first-child{  font-family: scada; font-size: 14px; font-weight: 400; color: #000; }
.wrappage .product-detail-container-right .size-guide-content-text table tr:first-child td p{ font-family: scada; font-size: 14px; color: #FFF; font-weight: 400; text-transform: lowercase; padding: 4px 34px; background: #bfbfbf; }

.wrappage .list-content-bottom{ display: inline-block; width: 100%; }
.wrappage .list-content-bottom .contact-information{ display: inline-block; width: 100%; min-height: 80px; background: #f7f7f7; line-height: 80px; padding: 0 10px;  margin: 30px 0 0; text-align: center; }
.wrappage .list-content-bottom .contact-information a{ float: none; display: inline-block; padding: 0 0 0 63px; font-family: oswald; font-size: 12px; font-weight: 400; color: #222222;}
.wrappage .list-content-bottom a span{ text-transform: uppercase; }
.wrappage .list-content-bottom a.contact-information1{background: url(../images/cultureking-bg-contact-information1.png) no-repeat left center;}
.wrappage .list-content-bottom a.contact-information2{background: url(../images/cultureking-bg-contact-information2.png) no-repeat left center; float: none; margin: 0 160px;}
.wrappage .list-content-bottom a.contact-information3 {background: url(../images/cultureking-bg-contact-information3.png) no-repeat left center; color: #2862a3;}
.wrappage .list-content-bottom a.contact-information3 span{ color: #222222;}

/***************************** End main-bottom-container***************************/

/***************************** Begin Footer Container***************************/
.pagewidth .footer-container {margin-top:20px;}
.footer-container{display: inline-block; width: 100%; margin-top: 30px; padding:0;}
.footer-container .container{padding:0;}
.footer-container .footer-container-top {padding:23px 30px;background:#5A5A5A;display:inline-block;width:100%;}
.footer-container .footer-container-top h3{font-family:pt sans;font-size:14px;color:#fff;font-weight:bold;margin-bottom:10px;}
.footer-container .footer-container-top .footer-top-left{float:left;}
.footer-container .footer-container-top .footer-top-left ul{margin:0;padding:0;}
.footer-container .footer-container-top .footer-top-left ul li{margin-bottom:5px;}
.footer-container .footer-container-top .footer-top-left ul li a{color:#D1D1D1 !important;font-family:pt sans;font-size:14px;font-weight:normal;}
.footer-container .footer-container-top .footer-top-left ul li a:hover{color:#fff !important;}
.footer-container .footer-container-top .footer-top-right{float:right;}
.footer-container .footer-container-top .footer-contact{}
.footer-container-top .footer-contact h2{font-size:30px;color:#C472A0;font-family: 'Varela', sans-serif;text-transform:uppercase;font-weight:bold;margin-bottom:10px;}
.footer-contact .footer-social a{margin-right:5px;}
.footer-contact .message{margin-top:10px;display:block;float:left;}
.block-footer-top h3 {color:#b25480;font-size:14px;font-family:verdana;font-weight:normal;margin-bottom:5px;}
.block-footer-top p {color:#000;font-size:12px;font-family:verdana;margin-bottom:10px;}
.footer-container .footer-newsletter,.footer-container .footer-payment{margin-top:10px;}
.footer-container .footer-newsletter a{background:#B25480;display:inline-block;color:#fff;font-size:14px;font-weight:bold;border-radius:3px;line-height:30px;padding:0px 22px;}
.footer-container .footer-payment{float:right;}
.footer-container .footer-payment h3{margin-bottom:15px;}


.footer-container-bottom{ display: inline-block; width: 100%; margin:0px;padding:0px;}
.footer-container-bottom .container{background:#F4F4F4;padding:15px 30px;}
.footer-container-bottom .footer-bottom-left{ float: left; width: 50%; font-size: 13px; }
.footer-container-bottom .footer-bottom-left .footer-link {float:left;margin-top:5px;}
.footer-container-bottom .footer-bottom-left .footer-link li{display:inline-block;float:left;padding:0px 10px;line-height:11px;background:url(../images/stfrock-icon-bg-footer-li.png) right center no-repeat;}
.footer-container-bottom .footer-bottom-left .footer-link li.first{padding-left:0;}
.footer-container-bottom .footer-bottom-left .footer-link li.last{border:0;background:none;}
.footer-container-bottom .footer-bottom-left .footer-link li a{font-family: arial; font-size: 11px; font-stretch:normal;text-transform:uppercase;text-decoration:none;color:#000;}
.footer-container-bottom .footer-bottom-left .footer-link li a:hover {color:#888;}
.footer-container-bottom .footer-bottom-left p{ margin:10px 0 5px; font-family: pt sans; font-size: 12px;font-weight: 400; color: #5A5A5A;}
.footer-container-bottom .footer-bottom-left p a{color: #000 !important;}
.footer-container-bottom .footer-bottom-left p a:hover{color: #888888 !important;}
.footer-container-bottom .footer-bottom-left a{color: #5A5A5A !important;margin-right:10px;}
.footer-container-bottom .footer-bottom-left a:hover{color: #0084C9 !important;}
.footer-container-bottom .footer-bottom-right{ float: right; width: 50%; text-align: right; }
.footer-container-bottom .footer-bottom-right a{}
.footer-container-bottom .footer-bottom-right a.last{ margin-right: 0; }
/***************************** End Footer Container ***************************/
/*20141023*/
body, td, .g-std{font-size: 14px;font-family:pt sans !important;}
.tab-content-m {float:left !important;width:100% !important;}


/*20141103*/
.pagewidth table.container tr.first{ display: none; }
 body, td, .g-std{ font-size: 14px; }
.pagewidth .stBadge{ margin-top: 0px !important; }
.pagewidth .footer-container-store{  background: url("../images/ebgames-bg-footer-container-store.png") no-repeat top center;}
.stBadge-accent{ display: none; }
#glbfooter{margin-top: 0;}
.pagewidth table.container tr.first{ display: none; }
.pagewidth .fpcc .countClass{font-family:pt sans; color: #333333;font-size: 16px;font-weight: normal; }
.pagewidth .fpcc .matchClass{ font-family:pt sans;color: #888888; font-size: 16px;font-weight: 400; }
.pagewidth .fpcc span.keywordClass{ font-family:pt sans;color: #000;font-size: 16px;font-weight: normal;background:none;}
.pagewidth  td.r3_c{ border-right: 0; border-left: 0; border-bottom: 0; -webkit-border-radius: 0px; -moz-border-radius: 0px; border-radius: 0px;}
.pagewidth  td.r3_c  .r3_cm   { padding:0; margin-top: 13px;  margin-left: 17px;}
.pagewidth .r3_t{ background: none; float: left; width: 680px; }
.pagewidth .r3_t  b{ margin-left: 0; background: none; border: 0; }
.pagewidth .r3_t  b i{ margin-right: 0; background: none; border: 0;}
.pagewidth #v4-18{ display: none; }
.pagewidth #v4-6  span.label{font-family:pt sans;color: #000;font-size: 16px; font-weight: normal; padding:  0 8px 0 15; margin-left: 0; padding-left: 10px;  }
.pagewidth #v4-14  span.label{font-family:pt sans; background: url(../images/cultureking-bg-sortby.png) no-repeat left center; color: #000; font-size: 16px; font-weight: normal; padding:  0 8px 0 15; margin-left: 0; padding-left: 10px;  }
.pagewidth #v4-6 span.pdmt .cur{border:1px solid #E5E5E5;width:auto;font-family:pt sans;background:#fff url(../images/samsung-icon-sortby.png) right 10px center no-repeat;min-width:120px;color: #999;font-size: 16px; font-weight: 400; display: inline-block; height: 27px; line-height: 24px;padding: 0 15px  0 15px; }
.pagewidth #v4-6 span.pdmt .cur#v4-15{ }
.pagewidth #v4-6 span.pdmt .cur#v4-9{   }
.pagewidth #v4-6 span.pdmt .cur img{ display: none; }
.pagewidth .r3_bl{ display: none; }
.pagewidth .ctrlbr{ border-bottom: 0; }
.pagewidth .ctrlbr #v4-7{ right: 37%; }
.pagewidth .ctrlbr #v4-13{ right: 20px;}
.pagewidth div.itemseparator{ border: 0;margin:0; }
.pagewidth table.gallery div.ttl a{font-family:pt sans;color: #000; font-size: 16px; font-weight: normal;text-transform: capitalize; }
.pagewidth table.gallery div.ttl a:hover{text-decoration:underline;}
.pagewidth .grid td.left{ border-left: 0; padding:0px; }

.pagewidth .grid td.gallery table.gallery{ 
    border:1px solid #ddd;
	margin:0 0 10px;
    height: 345px;
    -webkit-border-radius: 3px;
    -moz-border-radius: 3px;
    border-radius: 3px;
}
.pagewidth .grid td.gallery table.gallery:hover{border:1px solid #0057A4;}
.pagewidth .grid td.gallery table.gallery tr td.details table.fixed tr:first-child{ position: relative; }
.pagewidth .grid td.gallery {
    padding-right:10px;
    vertical-align: top;
}
.pagewidth .grid td.gallery:last-child {padding-right:0px;}
.pagewidth table.gallery .mi {
    display: inline-block;
    min-height: 16px;
    padding: 0 13px;
    text-align: left;
    width: 100%;
    margin-bottom: 5px;
	margin-top: 10px;
}
.pagewidth table.gallery .mi div a.ppr{ color: #959595; }
.pagewidth table.gallery div.ttl {
    margin: 2px 0 5px;
    padding: 0 13px;
}
.pagewidth table.gallery div.subtitle {
    color: #999999;
    font-family: arial;
    font-size: 13px;
    font-weight: 400;
    margin: 2px 0 8px;
    padding: 0 13px;
    font-style: italic;
    text-transform: lowercase;
}
.pagewidth table.gallery td span.stp{ display: none; }
.pagewidth table.gallery div.clearFullDiv .label{ font-size: 13px; color: #919191;}
.pagewidth .details span.ship {
    color: #0071BF;
    display: inline-block;
    font-size: 11px;
    font-weight: 400;
    line-height: 13px;
    position: absolute;
    left: 100%;
	font-stretch:normal;
	font-family:pt sans;
	text-transform:uppercase;
}
.pagewidth table.gallery table.fixed div.time2{font-family:arial; padding-left: 0; margin-top: 10px; position: relative;  }
.pagewidth table.gallery table.fixed div.time2 span{ float: left; color: #959595 !important; font-size: 11px !important;line-height: 13px; position: absolute; left: 95%;font-family:pt sans !important;}
.pagewidth table.gallery table.fixed div.time2 span.label{ left: 0;margin-top:-2px;padding:2px 0 2px 15px;font-weight:normal;}
.pagewidth td#CentralArea div.dynpg{ border:0;margin-top:0px;padding-top:0px;}
.pagewidth td#CentralArea div.dynpg .pager{margin:10px auto;}
.pagewidth .ctrlbr{ padding: 0 0 10px; position: relative;margin-top:-6px;}
.pagewidth .ctrlbr #v4-8{ margin: 0 0 10px; display: inline-block; right: 235px; background: url("../images/cultureking-icon-sortdownred.png") no-repeat 95% center; }
.pagewidth .ctrlbr #v4-14{ width:auto !important;;background: url("../images/cultureking-icon-sortdownred.png") no-repeat 95% center; margin: 0 0 10px; display: inline-block; right:25px; padding: 0 10px 0 0; }
div#v4-3{ border-bottom: 0; }
.pagewidth .rs_box{ border: 0; }
.pagewidth #v4-52{ margin-top:5px;}
.pagewidth .v4stabl{ padding-right: 20px; }
.pagewidth div.fpcc { line-height: 40px; border:0;padding:5px 20px;background:#F5F5F5;border:1px solid #ddd;}
.rs-pview {padding:0;margin-top:10px;}
.pagewidth .dynpg .l, .pagewidth .dynpg .r{ display: none; }
.pagewidth table.pgbc{ border: 0; background: none; }
.pagewidth .dynpg .prev a.disabled{ font-family: raleway; font-weight: 600;  }
.pagewidth .dynpg .prev a.enabled{ font-family: raleway; font-weight: 600; color: #333; }
.pagewidth .dynpg .next a.enabled{ font-family: raleway; font-weight: 600; color: #333;}
.pagewidth .dynpg .next a.disabled{ font-family: raleway; font-weight: 600; color: #666; display: none;}
.pagewidth .dynpg td.pages a.disabled:visited{
    font-family: raleway;
    font-weight: 600;
    padding: 0 5px;
}
.pagewidth td.pages a{margin-right:8px;}
.pagewidth td.pages a.enabled{
    color: #000;
    font-family: pt sans;
    font-weight: normal;
    padding:4px 8px;
    font-size: 16px;
}
.pagewidth td.pages a:hover{
	color:#B8B8B8;
}
.pagewidth 
element.style {
    width: 140px;
}
*:before, *:after {
    box-sizing: border-box;
}
*:before, *:after {
    box-sizing: border-box;
}
table.gallery td.picture div.image {  margin: 23px auto 0; }
.pagewidth td#CentralArea span.pdmt{ position: absolute; padding-right: 0; bottom: 100%; }
.pagewidth .cmpBr{ display: none; }

.pagewidth td#CentralArea div.v4stabl{ display:none;}
.pagewidth .olp-mr{ display: none;}
.pagewidth .olp-tl p{ display: none; }
.olp-tl, .olp-tr, .olp-bl, .olp-br{ border: 0;}
.olp-tl, .olp-bl, .olp-bl p{ background: none;}
.olp-ml{ border: 0;}
.olp-tl p{ border: 0;}
.olp-tr, .olp-br, .olp-mr{ background: none; }
.olp-bl div{ border: 0; display: none; }
.ml-pm .olp-cnt{ border: 1px solid #e5e5e5; padding: 10px; }
.pagewidth .dynpg td.pages a.disabled{font-size: 16px; font-weight: normal;padding:4px 8px;font-family:pt sans; color: #B8B8B8;  }
.pagewidth .pipe{ display: none;}

/*20141128*/
.menu-container .menu-content ul.menu li span.icon-cat{ display: none; }
.menu-container .menu-content ul.menu li ul.menu-level-2{ display: none;}
span.icon-cat{ display: none;float:right;background:url(../images/samsung-icon-cate-left.png) center no-repeat;text-indent:-9999px;line-height:48px;width:40px;cursor:pointer;}
span.icon-cat.active {background:url(../images/samsung-icon-cate-left-active.png) center no-repeat;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li.parent .icon-cat{display:inline-block;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li.parent .sub-category .icon-cat{display:none;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li .sub-category{display:none;background:#fff;padding:10px 0px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu{ display: inline-block; width: 100%;padding:0px;border:1px solid #ddd;background:#F5F5F5;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li, .pagewidth .col-left .customer-service-container ul li{ display: inline-block; width: 100%; position: relative;margin-bottom:0px;min-height:48px;border-bottom:1px solid #ddd;padding-left:0px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li a, .pagewidth .col-left .customer-service-container ul li a{font-size:16px;display: inline-block; color: #000;font-family:pt sans; padding:0 0 0 20px;line-height: 48px;font-weight:normal;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li.first a{}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:last-child {border:0;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li span.icon-click{ background: url("../images/target-icon-click-desktop.png") no-repeat center center; display: inline-block; width: 100%; width: 8px; height: 25px; text-indent: -9999px; position: absolute; right: 15px;  }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li { padding: 0 12px 0 18px;border:0;min-height:35px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li a{ font-size: 16px;font-weight:normal;font-family:pt sans;line-height:35px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li span.icon-click{ right: 27px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 ul li a{ font-size: 12.99px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 , .pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 ul{margin-top:0px;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover a{}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover span.icon-click{ background: url(../images/target-icon-click-desktop-hover.png) no-repeat center center; }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover  ul.menu-level-2 li span.icon-click{ background: url(../images/target-icon-click-desktop.png) no-repeat center center; }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover ul.menu-level-2{}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover ul.menu-level-2 li a{ background: none; }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li:hover ul.menu-level-2 li a{text-decoration:none;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li a:hover{text-decoration:underline;color:#0057A4;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li:hover ul li a{ background: none; }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li:hover ul a{ background: none;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 li:hover span.icon-click{ background: url(../images/target-icon-click-desktop-hover.png) no-repeat center center; }
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 ul{ display: block;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 ul.menu-level-3{ display: none;}
.pagewidth .col-left .block-category-conatiner .block-category-content ul.menu li ul.menu-level-2 ul li:hover a{ color: #000;}

.pagewidth .col-left .customer-service-container{ display: inline-block; width: 100%;}
.pagewidth .col-left .customer-service-container ul{padding:0px;border:1px solid #ddd;background:#F5F5F5;}
.pagewidth .col-left .customer-service-container ul li.last{border-bottom:0;}
.pagewidth .col-left .customer-service-container ul li a{display:block;background:url(../images/samsung-icon-cate-left.png) right 20px center no-repeat;}
.pagewidth .col-left .customer-service-container ul li a:hover{background:#fff url(../images/samsung-icon-cate-left.png) right 20px center no-repeat;}
.pagewidth .col-left .customer-service-container ul li a.active{background:#fff url(../images/samsung-icon-cate-left.png) right 20px center no-repeat;}

.footer-container .footer-container-top .block-footer-content.block-footer-content-menu ul li ul.menu-level-2{display:none;}
/*Retina graphics!*/
@media only screen and (-webkit-min-device-pixel-ratio: 1.5),
	   only screen and (min--moz-device-pixel-ratio: 1.5),
	   only screen and (min-device-pixel-ratio: 1.5){

	#fancybox-loading, .fancybox-close, .fancybox-prev span, .fancybox-next span {
		background-image: url('fancybox_sprite@2x.png');
		background-size: 44px 152px; /*The size of the normal image, half the size of the hi-res image*/
	}

	#fancybox-loading div {
		background-image: url('fancybox_loading@2x.gif');
		background-size: 24px 24px; /*The size of the normal image, half the size of the hi-res image*/
	}
}

.pagewidth table.gallery td.bin-content{ width: 80%; position: relative; }
.pagewidth table.gallery table.fixed td img{ margin: 0 0 0 13px; }
.pagewidth table.gallery td.basics{ position: relative; }
.pagewidth table.gallery td.bin-content span.bin{float:right;right: 10px;margin-right:10px; top: 0; color: #767676;font-size: 16px; font-weight: normal;font-family:pt sans; line-height: 24px; }
.pagewidth table.gallery div.clearFullDiv{ margin-top: 10px; }
.pagewidth table.gallery div.clearFullDiv span.label{color:#0071BF !important;padding:0 0 0 15px;font-size:11px !important;}
.pagewidth .dynpg .prev a.disabled{ background: none; float: left; width: 18px; text-indent: -9999px; }
.pagewidth .dynpg .prev a.enabled{ background: url("../images/samsung-prev-page.png") no-repeat center center; float: left; width: 5px; height: 13px; text-indent: -9999px;margin-right:8px;}
.pagewidth .dynpg .next a.enabled{ background: url("../images/samsung-next-page.png") no-repeat center center; float: left; width: 5px; height: 13px; text-indent: -9999px;margin-left:8px;}
.pagewidth .dynpg .next a.enabled:first-child, .pagewidth .dynpg .prev a.enabled:first-child, .pagewidth .dynpg .prev a.disabled img, .pagewidth .dynpg .prev a.enabled img, .pagewidth .dynpg .next a.enabled img, .pagewidth .dynpg .next a.disabled img { display: none;}
.pagewidth td.gallery td.picture{}
.whiter-rcp {border:none;}
/* End fanxybox */
/* Fixed Mobile*/
@media (min-width: 1200px) { 
    
}

@media (max-width: 1199px) {
    
}

@media (min-width: 993px) and (max-width: 1199px){
	.pagewidth .container {width:1140px !important;}
	.zoomContainer {display:none !important;}
	.wrappage .header-container .header-top .header-link ul li a {padding:0px 15px;}
	.wrappage .search-container {width:245px;}
	.wrappage .feature-product-content {padding:0px 105px;}
	.wrappage .product-thumb {margin-left:60px;}
}

@media (max-width: 992px) {
	.pagewidth .container {width:1140px !important;}
	.pagewidth .v4stabl {padding-right:20px;}	
	.zoomContainer {display:none !important;}
	.wrappage .search-container {width:195px;}
	.wrappage .header-content .logo {margin-left:0;}
	.wrappage .header-container .header-top .header-link {margin-left:10px;}
	.wrappage .header-container .header-top .header-link ul li a {padding:0px 8px;font-size:13px;} 
	.wrappage .menu-content ul.menu {margin-left:82px;}
	.wrappage .bnt-container .btn-cart a {width:130px;line-height:45px;}
	.wrappage .bnt-container .btn-watchlist {margin-left:25px;}
	.wrappage .bnt-container .btn-watchlist a {line-height:45px;}
	.wrappage .footer-container-bottom .footer-bottom-left {width:55%;}
	.wrappage .footer-container-bottom .footer-bottom-right {width:40%;}
	.pagewidth .footer-container {width:1140px !important;}
	.pagewidth .feature-product-content .bx-controls-direction a.bx-next {left:20px;}
	.pagewidth .feature-product-content .bx-controls-direction a.bx-prev {right:20px;}
	.wrappage .product-thumb {margin-left:70px;}
	.subpage-content {min-height:850px;}
	.pagewidth .grid td.gallery:last-child {padding-right:10px;}
	.pagewidth div.fpcc {margin-right:10px;}
}

@media (min-width: 768px) and (max-width: 992px) {
}

@media (max-width: 767px) {
	.pagewidth .container {width:1140px !important;}
	.zoomContainer {display:none !important;}
	.wrappage .header-container .header-top {min-height:50px;text-align:center;}
	.wrappage .header-content .logo {float:none;}
	.wrappage .top-container,.wrappage .header-container .header-top .header-link,.wrappage .search-container {display:none;}
	.wrappage .promotion {display:none;}
	.wrappage .menu-content ul.menu {display:none;z-index:99999;position:absolute;top:100%;width:100%;margin:0;background:#fff;padding:10px 30px;}
	.wrappage .menu-content .menu-all {display:none;}
	.wrappage .menu-content .menu-all.shop-mobile{display:inline-block;background:url(../images/samsung-icon-shop-mobile.png) left center no-repeat;padding-left:25px;cursor:pointer;}
	.wrappage .header-bottom {position:relative;}
	.wrappage .header-bottom.active{}
	.wrappage .menu-content ul.menu li {width:100%;}
	.wrappage .menu-content ul.menu li a{padding:0;line-height:30px;}
	.wrappage .bnt-container {display:none;}
	.wrappage .product-shop-container {margin-bottom:30px;}
	.wrappage .feature-product-content {padding:0px 75px;}
	.wrappage .feature-product-content .bx-controls-direction a.bx-next {left:15px;}
	.wrappage .feature-product-content .bx-controls-direction a.bx-prev {right:15px;}
	.wrappage .footer-container .footer-container-top .footer-top-left ,.wrappage .footer-container .footer-container-top h3{display:none;}
	.wrappage .footer-container .footer-container-top .footer-top-right {width:100%;text-align:center;}
	.wrappage .footer-container .footer-container-top{padding:15px 30px 23px;}
	.wrappage .footer-container .footer-payment {float:none;}
	.wrappage .footer-container-bottom .footer-bottom-left ,.wrappage .footer-container-bottom .footer-bottom-right {width:100%;text-align:center;}
	.wrappage .footer-container-bottom .footer-bottom-right {margin-top:15px;}
	.wrappage .list-container {padding:15px 0 0;}
	.wrappage .footer-container-bottom .footer-bottom-left a {display:none;}
	
}

@media (max-width: 560px) {
	.pagewidth .container {width:1140px !important;}
	.zoomContainer {display:none !important;}
	.wrappage .product-thumb {margin-left:0;}
	.wrappage .feature-product-content {padding:0px 110px;}
	.wrappage #tabs .tab-link {padding:10px 0px;}
	.wrappage #tabs ul.ui-tabs-nav {position:relative;}
	.wrappage #tabs ul.ui-tabs-nav li {width:100%;margin:0;padding:0;}
}

@media (max-width: 400px) {
	.pagewidth .container {width:1140px !important;}
	.pagewidth #CentralArea {padding-right:15px;}
	.pagewidth .v4stabl {padding-right:20px;}
	.zoomContainer {display:none !important;}
	.wrappage .feature-product-content {padding:0px 55px;}
	.wrappage .feature-product-content li {min-height:315px;}
	.wrappage .product-thumb ul li {margin:0 9px 9px 0;}
	.wrappage .list-container .list-content-top {padding:0px 15px;}
}
@media (max-width: 320px) {
	.wrappage .feature-product-content li {}
	.wrappage .feature-product-content {padding:0 0 0 50px;}
	.wrappage #tabs .tab-content h2.tab-title {padding-right:15px;}
}
@media screen and (-webkit-min-device-pixel-ratio:0){
	
}
@media screen and (-webkit-min-device-pixel-ratio:0) { 
   
}