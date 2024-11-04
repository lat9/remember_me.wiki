Starting with v2.1.0 of "Remember Me", template-override files are no longer distributed. Instead, refer to this Wiki article for the hand-edits required.

## `includes/templates/YOUR_TEMPLATE/templates/tpl_login_default.php`
There are two (2) additions required to this template for the "Remember Me" functionality; using the Zen Cart 2.0.1 `template_default` version of the file as the change-basis.

First, find this section:
```php

        <fieldset class="floatingBox forward">
            <legend><?php echo HEADING_RETURNING_CUSTOMER_SPLIT; ?></legend>
            <div class="information"><?php echo TEXT_RETURNING_CUSTOMER_SPLIT; ?></div>
            <?php echo zen_draw_form('loginForm', zen_href_link(FILENAME_LOGIN, 'action=process' . (isset($_GET['gv_no']) ? '&gv_no=' . preg_replace('/[^0-9.,%]/', '', $_GET['gv_no']) : ''), 'SSL'), 'post', 'id="loginForm"'); ?>

            <label class="inputLabel" for="login-email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
            <?php echo zen_draw_input_field('email_address', '', 'size="18" id="login-email-address" autofocus autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
            <br class="clearBoth">

            <label class="inputLabel" for="login-password"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', 'size="18" id="login-password" autocomplete="current-password" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
            <br class="clearBoth">

            <div class="buttonRow forward"><?php echo zen_image_submit(BUTTON_IMAGE_LOGIN, BUTTON_LOGIN_ALT); ?></div>
            <div class="buttonRow back important"><?php echo '<a href="' . zen_href_link(FILENAME_PASSWORD_FORGOTTEN, '', 'SSL') . '">' . TEXT_PASSWORD_FORGOTTEN . '</a>'; ?></div>
            <?php echo '</form>'; ?>
        </fieldset>
```
... and add the commented block:
```php

        <fieldset class="floatingBox forward">
            <legend><?php echo HEADING_RETURNING_CUSTOMER_SPLIT; ?></legend>
            <div class="information"><?php echo TEXT_RETURNING_CUSTOMER_SPLIT; ?></div>
            <?php echo zen_draw_form('loginForm', zen_href_link(FILENAME_LOGIN, 'action=process' . (isset($_GET['gv_no']) ? '&gv_no=' . preg_replace('/[^0-9.,%]/', '', $_GET['gv_no']) : ''), 'SSL'), 'post', 'id="loginForm"'); ?>

            <label class="inputLabel" for="login-email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
            <?php echo zen_draw_input_field('email_address', '', 'size="18" id="login-email-address" autofocus autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
            <br class="clearBoth">

            <label class="inputLabel" for="login-password"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', 'size="18" id="login-password" autocomplete="current-password" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
            <br class="clearBoth">
<?php
//-bof-remember_me-lat9 *** 1 of 2 ***
echo (isset($remember_me) && is_object($remember_me)) ? $remember_me->create_checkbox() : '';
//-bof-remember_me-lat9 *** 1 of 2 ***
?>
            <div class="buttonRow forward"><?php echo zen_image_submit(BUTTON_IMAGE_LOGIN, BUTTON_LOGIN_ALT); ?></div>
            <div class="buttonRow back important"><?php echo '<a href="' . zen_href_link(FILENAME_PASSWORD_FORGOTTEN, '', 'SSL') . '">' . TEXT_PASSWORD_FORGOTTEN . '</a>'; ?></div>
            <?php echo '</form>'; ?>
        </fieldset>
```

Next, find this section:
```php
        <fieldset>
            <legend><?php echo HEADING_RETURNING_CUSTOMER; ?></legend>

            <label class="inputLabel" for="login-email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
            <?php echo zen_draw_input_field('email_address', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_email_address', '40') . ' id="login-email-address" autofocus autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
            <br class="clearBoth">

            <label class="inputLabel" for="login-password"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', 40) . ' id="login-password" autocomplete="current-password" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
            <br class="clearBoth">
            <?php echo zen_draw_hidden_field('securityToken', $_SESSION['securityToken']); ?>
        </fieldset>
```
... and add the commented block:
```php
        <fieldset>
            <legend><?php echo HEADING_RETURNING_CUSTOMER; ?></legend>

            <label class="inputLabel" for="login-email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
            <?php echo zen_draw_input_field('email_address', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_email_address', '40') . ' id="login-email-address" autofocus autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
            <br class="clearBoth">

            <label class="inputLabel" for="login-password"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', 40) . ' id="login-password" autocomplete="current-password" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
            <br class="clearBoth">
<?php
//-bof-remember_me-lat9 *** 2 of 2 ***
echo (isset($remember_me) && is_object($remember_me)) ? $remember_me->create_checkbox() : '';
//-bof-remember_me-lat9 *** 2 of 2 ***
?>
            <?php echo zen_draw_hidden_field('securityToken', $_SESSION['securityToken']); ?>
        </fieldset>
```

## `includes/templates/YOUR_TEMPLATE/templates/tpl_modules_create_account.php`
There is one (1) addition required to this template for the "Remember Me" functionality; using the Zen Cart 2.0.1 `template_default` version of the file as the change-basis.

Find this section:
```php
<fieldset>
<legend><?php echo TABLE_HEADING_LOGIN_DETAILS; ?></legend>
<label class="inputLabel" for="email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
<?php echo zen_draw_input_field('email_address', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_email_address', '40') . ' id="email-address" autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
<br class="clearBoth">

<?php
  if ($display_nick_field == true) {
?>
<label class="inputLabel" for="nickname"><?php echo ENTRY_NICK; ?></label>
<?php echo zen_draw_input_field('nick','', zen_set_field_length(TABLE_CUSTOMERS, 'customers_nick', '32') . ' id="nickname" placeholder="' . ENTRY_NICK_TEXT . '"'); ?>
<br class="clearBoth">
<?php
  }
?>

<label class="inputLabel" for="password-new"><?php echo ENTRY_PASSWORD; ?></label>
<?php echo zen_draw_password_field('password', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', '20') . ' id="password-new" autocomplete="new-password" placeholder="' . ENTRY_PASSWORD_TEXT . '"'. ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
<br class="clearBoth">

<label class="inputLabel" for="password-confirm"><?php echo ENTRY_PASSWORD_CONFIRMATION; ?></label>
<?php echo zen_draw_password_field('confirmation', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', '20') . ' id="password-confirm" autocomplete="new-password" placeholder="' . ENTRY_PASSWORD_CONFIRMATION_TEXT . '"'. ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
<br class="clearBoth">
</fieldset>
```
... and add the commented block:
```php
<fieldset>
<legend><?php echo TABLE_HEADING_LOGIN_DETAILS; ?></legend>
<label class="inputLabel" for="email-address"><?php echo ENTRY_EMAIL_ADDRESS; ?></label>
<?php echo zen_draw_input_field('email_address', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_email_address', '40') . ' id="email-address" autocomplete="username" placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); ?>
<br class="clearBoth">

<?php
  if ($display_nick_field == true) {
?>
<label class="inputLabel" for="nickname"><?php echo ENTRY_NICK; ?></label>
<?php echo zen_draw_input_field('nick','', zen_set_field_length(TABLE_CUSTOMERS, 'customers_nick', '32') . ' id="nickname" placeholder="' . ENTRY_NICK_TEXT . '"'); ?>
<br class="clearBoth">
<?php
  }
?>

<label class="inputLabel" for="password-new"><?php echo ENTRY_PASSWORD; ?></label>
<?php echo zen_draw_password_field('password', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', '20') . ' id="password-new" autocomplete="new-password" placeholder="' . ENTRY_PASSWORD_TEXT . '"'. ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
<br class="clearBoth">

<label class="inputLabel" for="password-confirm"><?php echo ENTRY_PASSWORD_CONFIRMATION; ?></label>
<?php echo zen_draw_password_field('confirmation', '', zen_set_field_length(TABLE_CUSTOMERS, 'customers_password', '20') . ' id="password-confirm" autocomplete="new-password" placeholder="' . ENTRY_PASSWORD_CONFIRMATION_TEXT . '"'. ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); ?>
<br class="clearBoth">
<?php 
//-bof-remember_me-lat9 *** 1 of 1 ***
echo (isset($remember_me) && is_object($remember_me)) ? $remember_me->create_checkbox() : '';
//-bof-remember_me-lat9 *** 1 of 1 ***
?>
</fieldset>
```

## `includes/templates/YOUR_TEMPLATE/templates/tpl_login_guest.php`
If your site also uses the [One Page Checkout](https://www.zen-cart.com/downloads.php?do=file&id=2095) plugin, you'll also need to add the "Remember Me" block to this template; using OPC's v2.4.1 `template_default` version of the file as the change-basis.

Find this section:
```php
                // -----
                // Existing customer login
                //
                case 'L':
?>
        <h2><?php echo HEADING_RETURNING_CUSTOMER_OPC; ?></h2>
        <div class="information"><?php echo TEXT_RETURNING_CUSTOMER_OPC; ?></div>
<?php 
                    echo zen_draw_form($login_formname, zen_href_link(FILENAME_LOGIN, 'action=process' . (isset($_GET['gv_no']) ? '&gv_no=' . preg_replace('/[^0-9.,%]/', '', $_GET['gv_no']) : ''), 'SSL'), 'post', 'id="loginForm"'); 
?>
        <div class="opc-label"><?php echo ENTRY_EMAIL_ADDRESS; ?></div>
<?php 
                    echo zen_draw_input_field('email_address', '', 'size="18" id="login-email-address" autofocus placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); 
?>
        <div class="opc-label"><?php echo ENTRY_PASSWORD; ?></div>
<?php 
                    echo zen_draw_password_field('password', '', 'size="18" id="login-password" autocomplete="off" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : '')); 
?>
        <div class="buttonRow" id="opc-pwf"><?php echo '<a href="' . zen_href_link(FILENAME_PASSWORD_FORGOTTEN, '', 'SSL') . '">' . TEXT_PASSWORD_FORGOTTEN . '</a>'; ?></div>
        <div class="buttonRow"><?php echo zen_image_submit(BUTTON_IMAGE_LOGIN, BUTTON_LOGIN_ALT); ?></div>
```
... and add the commented block:
```php
                // -----
                // Existing customer login
                //
                case 'L':
?>
        <h2><?php echo HEADING_RETURNING_CUSTOMER_OPC; ?></h2>
        <div class="information"><?php echo TEXT_RETURNING_CUSTOMER_OPC; ?></div>
<?php 
                    echo zen_draw_form($login_formname, zen_href_link(FILENAME_LOGIN, 'action=process' . (isset($_GET['gv_no']) ? '&gv_no=' . preg_replace('/[^0-9.,%]/', '', $_GET['gv_no']) : ''), 'SSL'), 'post', 'id="loginForm"'); 
?>
        <div class="opc-label"><?php echo ENTRY_EMAIL_ADDRESS; ?></div>
<?php 
                    echo zen_draw_input_field('email_address', '', 'size="18" id="login-email-address" autofocus placeholder="' . ENTRY_EMAIL_ADDRESS_TEXT . '"' . ((int)ENTRY_EMAIL_ADDRESS_MIN_LENGTH > 0 ? ' required' : ''), 'email'); 
?>
        <div class="opc-label"><?php echo ENTRY_PASSWORD; ?></div>
<?php 
                    echo zen_draw_password_field('password', '', 'size="18" id="login-password" autocomplete="off" placeholder="' . ENTRY_REQUIRED_SYMBOL . '"' . ((int)ENTRY_PASSWORD_MIN_LENGTH > 0 ? ' required' : ''));
//-bof-remember_me-lat9 *** 1 of 1 ***
echo (isset($remember_me) && is_object($remember_me)) ? $remember_me->create_checkbox() : '';
//-bof-remember_me-lat9 *** 1 of 1 ***
?>
        <div class="buttonRow" id="opc-pwf"><?php echo '<a href="' . zen_href_link(FILENAME_PASSWORD_FORGOTTEN, '', 'SSL') . '">' . TEXT_PASSWORD_FORGOTTEN . '</a>'; ?></div>
        <div class="buttonRow"><?php echo zen_image_submit(BUTTON_IMAGE_LOGIN, BUTTON_LOGIN_ALT); ?></div>
```

## `/includes/templates/YOUR_TEMPLATE/templates/tpl_checkout_success_guest.php`
If your site also uses the [One Page Checkout](https://www.zen-cart.com/downloads.php?do=file&id=2095) plugin, you'll also need to add the "Remember Me" block to this template; using OPC's `template_default` version of the file as the change-basis.

Find this section:
```php
<?php
if ($offer_account_creation) {
?>
    <div id="checkoutSuccessGuestPassword">
        <hr />
        <p><?php echo TEXT_GUEST_ADD_PWD_TO_CREATE_ACCT; ?></p>
        
        <?php echo zen_draw_form('guest-pwd', zen_href_link(FILENAME_CHECKOUT_SUCCESS, 'action=create_account', 'SSL'), 'post'); ?>
            <label class="inputLabel" for="password-new"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', 'id="password-new" autocomplete="off" placeholder="' . ENTRY_PASSWORD_TEXT . '"'); ?>

            <label class="inputLabel" for="password-confirm"><?php echo ENTRY_PASSWORD_CONFIRMATION; ?></label>
            <?php echo zen_draw_password_field('confirmation', '', 'id="password-confirm" autocomplete="off" placeholder="' . ENTRY_PASSWORD_CONFIRMATION_TEXT . '"'); ?>
            
            <h3><?php echo ENTRY_EMAIL_PREFERENCE; ?></h3>
<?php
    if (ACCOUNT_NEWSLETTER_STATUS != 0) {
?>
            <div class="custom-control custom-checkbox">
                <?php echo zen_draw_checkbox_field('newsletter', '1', false, 'id="newsletter-checkbox"'); ?>
                <label class="custom-control-label checkboxLabel" for="newsletter-checkbox"> <?php echo ENTRY_NEWSLETTER; ?></label>
            </div>
            <?php echo(zen_not_null(ENTRY_NEWSLETTER_TEXT) ? '<span class="alert">' . ENTRY_NEWSLETTER_TEXT . '</span>': ''); ?>
<?php 
    } 
?>
```

... and add the commented block:
```php
<?php
if ($offer_account_creation) {
?>
    <div id="checkoutSuccessGuestPassword">
        <hr />
        <p><?php echo TEXT_GUEST_ADD_PWD_TO_CREATE_ACCT; ?></p>
        
        <?php echo zen_draw_form('guest-pwd', zen_href_link(FILENAME_CHECKOUT_SUCCESS, 'action=create_account', 'SSL'), 'post'); ?>
            <label class="inputLabel" for="password-new"><?php echo ENTRY_PASSWORD; ?></label>
            <?php echo zen_draw_password_field('password', '', 'id="password-new" autocomplete="off" placeholder="' . ENTRY_PASSWORD_TEXT . '"'); ?>

            <label class="inputLabel" for="password-confirm"><?php echo ENTRY_PASSWORD_CONFIRMATION; ?></label>
            <?php echo zen_draw_password_field('confirmation', '', 'id="password-confirm" autocomplete="off" placeholder="' . ENTRY_PASSWORD_CONFIRMATION_TEXT . '"'); ?>
<?php
//-bof-remember_me-lat9 *** 1 of 1 ***
echo (isset($remember_me) && is_object($remember_me)) ? $remember_me->create_checkbox() : '';
//-bof-remember_me-lat9 *** 1 of 1 ***
?>            
            <h3><?php echo ENTRY_EMAIL_PREFERENCE; ?></h3>
<?php
    if (ACCOUNT_NEWSLETTER_STATUS != 0) {
?>
            <div class="custom-control custom-checkbox">
                <?php echo zen_draw_checkbox_field('newsletter', '1', false, 'id="newsletter-checkbox"'); ?>
                <label class="custom-control-label checkboxLabel" for="newsletter-checkbox"> <?php echo ENTRY_NEWSLETTER; ?></label>
            </div>
            <?php echo(zen_not_null(ENTRY_NEWSLETTER_TEXT) ? '<span class="alert">' . ENTRY_NEWSLETTER_TEXT . '</span>': ''); ?>
<?php 
    } 
?>
```