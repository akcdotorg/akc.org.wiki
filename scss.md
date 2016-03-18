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
  * 

# Colors

stuff

# Mixins

stuff