These are user-provided configurations that have been reported to work.

Please report successful configurations and probably share a few insights or provide warnings for common errors or pitfalls.

You can use the following template:

    ## Foo Auth Solution
    Gem name: `omniauth-foo`
    Configuration example:
    ```yaml
    - { name: 'foo', ...}
    ```
    Common errors/pitfalls:
    * ...


# Examples

##Non-Working PAM Configuration
Authentication via PAM isn't officially supported (https://github.com/gitlabhq/gitlabhq/issues/2126)

###Install Process

* Have the libpam0g-dev package installed
* Create the PAM module for rpam's use (http://rpam.rubyforge.org/): cp /etc/pam.d/login /etc/pam.d/rpam
* NB:The canonical omniauth-pam gem is horrendously out of date (not including the fix in https://github.com/nickcharlton/omniauth-pam/commit/eb58d8f95a2cc03156f908cf488ce3591e74c1cd)
* Add gem 'omniauth-pam', :git => 'git://github.com/nickcharlton/omniauth-pam.git' to Gemfile and do a bundle update
* NB: The rpam gem omniauth-pam includes is actually rpam-ruby19 - not the obsolete rpam gem
* NB:Adding PAM to the gitlab.yml with - { name: 'PAM' } won't work
* Add config.omniauth :PAM to the config/initalizers/devise.rb file
* The link to use PAM will now appear on the login page

But this is as far as I was able to get - https://github.com/canweriotnow/rpam-ruby19/issues/5 is a blocker.

The readme for rpam-ruby19 notes that "Users whould be aware that on systems using shadow passwords, authentication of users other than the current user will fail unless either a) the authenticating Ruby code is executed as root or, b) /sbin/unix_chkpwd is suid root (or sgid shadow)."

But their soluton (chmod 2755 /sbin/unix_chkpwd) doesn't work on a current Ubuntu system. Thus, the user executing unix_chkpwd via PAM can only check their own password and no other.

## Working [kerberos](https://github.com/jgraichen/omniauth-kerberos/) Configuration
Authentication via kerberos isn't officially supported.

### Install Process
* Have the  `libkrb5-dev` package installed
* Add `gem 'omniauth-kerberos', '0.2.0'` to Gemfile and do a bundle update (`bundle install --without development test mysql --no-deployment`)
* Adding kerberos to the gitlab.yml with `- { name: 'kerberos' }` is necessary, but insufficient : the next step is essential
* Add to the `config/initializers/devise.rb` file

      ```ruby
      config.omniauth :kerberos,
        :title => 'Super auth kerberos qui roxe du poney'
      ```

* Add icons for the new provider into the `vendor/assets/images/authbuttons` directory, you can find some more popular ones over [here](https://github.com/intridea/authbuttons)
* Restart GitLab
* The link to use kerberos backend will now appear on the login page :-)

## Working [CAS](https://github.com/dlindahl/omniauth-cas) Configuration
Authentication via CAS isn't officially supported.

### Install Process
* Add `gem 'omniauth-cas'` to Gemfile and do a bundle update (`bundle install --without development test mysql --no-deployment`)
* Add CAS to the gitlab.yml with `- { name: 'cas' }` under `providers:`
* Add to the `config/initializers/devise.rb` file

      ```ruby
      config.omniauth :cas, url: 'https://sso.example.com/', disable_ssl_verification: false
      ```

* Restart GitLab

## Working [Tequila](https://github.com/twowordbird/omniauth-tequila) Configuration
Authentication via Tequila isn't officially supported.

### Install Process
* Add `gem 'omniauth-tequila'` to Gemfile and do a bundle update (`bundle install --without development test postgres --path vendor/bundle --no-deployment`)
* Add Tequila to gitlab.yml under `providers:`
      ```ruby
      - { name: 'tequila', request_info: {
            name: 'displayname',
            email: 'email' } }
      ```
* All OmniAuth providers are currently (as of 6-2-stable) expected to take app_secret and app_id as required arguments. Thus we have to replace the contents of the `Gitlab.config.omniauth.providers.each do |provider|` block in `config/initializers/devise.rb` with
      ```ruby
    reqargs = []
    reqargs << provider['app_id'] << provider['app_secret'] if provider['app_id'] and provider['app_secret']

    case provider['args']
    when Array
      # An Array from the configuration will be expanded.
      config.omniauth provider['name'].to_sym, *reqargs, *provider['args']
    when Hash
      # A Hash from the configuration will be passed as is.
      config.omniauth provider['name'].to_sym, *reqargs, provider['args']
    else
      config.omniauth provider['name'].to_sym, *reqargs, provider['app_secret']
    end
      ```
* Restart GitLab