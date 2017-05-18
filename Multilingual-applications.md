## Managing your translations from an admin panel
- [Laravel Translation Manager](https://github.com/barryvdh/laravel-translation-manager)

## Translating routes
- [Laravel Localization](https://github.com/mcamara/laravel-localization)

## Using translations in Vue

This is a trick from a [Laracasts discussion](https://laracasts.com/discuss/channels/vue/use-trans-in-vuejs?page=1).

Add the next script to the head of your master blade template:

    <script>
        <?php
            // copy all translations from /resources/lang/CURRENT_LOCALE/* to global JS variable
            $lang_files = File::files(resource_path() . '/lang/' . App::getLocale());
            $translations = [];
            foreach ($lang_files as $f)
            {
                $filename = pathinfo($f)['filename'];
                $translations[$filename] = trans($filename);
            }
        ?>

        window.translations = {!! json_encode($translations) !!};
    </script>

Extend the Vue prototype with the following method (in your `app.js` or `bootstrap.js`):

    // Put that before your components registration.
    Vue.mixin({
        methods: {
            __: function (key) {
                return _.get(window.translations, key, key);
            }
        }
    });

Then, you can use `__('translation-string')` function in your Vue templates!

    {{ __('orders.add') }}
