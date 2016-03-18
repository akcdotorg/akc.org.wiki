We're attempting to standardize a few behaviors in our new SCSS, to wit:

# Breakpoints

We're defining the breakpoints themselves in one place, and referencing from there: public_html/assets/akcorg/scss/_2-variables.scss. There are variables set there, such as $small, $small-to-medium, etc. To use breakpoints in css rules, do it like so:

	#akcorg-header {
		.logo {
			font-size:4.72222em;
			position:absolute;
			color:$teal;
			@media #{$small} {
				// Rules for the small breakpoint here
			}
		}
	}

The way that we're intending to expose/hide various elements at various breakpoints is by applying a series of classes to the elements of the DOM:
  * small-only, medium-only, large-only: appear only at that breakpoint.
  * no-small, no-medium, no-large: exclude rule from that breakpoint.
  * no-portrait, no-landscape: apply only to that orientation.
  * portrait-only, landscape-only: exclude rule from the opposite orientation.

Do **NOT** replicate the functionality of these with additional classes. If you see a need for anything else, let's discuss.

# Colors

Colors are also defined in one place, and referenced from there: public_html/assets/akcorg/scss/_settings.scss

When coming across another color **NOT** included there, let's discuss, and we'll add as-needed.

Use colors like so, with the variable name rather than the hexadecimal value:

	.open .secondary-nav {
		background-color:$teal;
	}

Doing so allows us to update $teal in one place, rather than tracking down umpteen million instances of #01d4b4

# Visibility/Hiding

When wanting to ensure that something is hidden, or that something which might be hidden otherwise is not hidden, use the element-visible and element-invisible mixins:

	.large-only { @include element-visible; }
	.no-large { @include element-invisible; }


# Available Mixins

When you want to know what exactly a mixin does, search the codebase within public_html/assets/akcorg for the definition of the mixin. The same applies to questions of the usage of them: look through the codebase to see how they have been used successfully.