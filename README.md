# Study MBBS Abroad

A responsive information site for students comparing international medical programmes. A single page brings together the benefits of studying abroad, destination options, admissions information and an enquiry form.

**Built with** HTML, CSS, Bootstrap 5.3.3 and JavaScript.

## Preview locally

From the repository root, run the following command and open [localhost:8000](http://localhost:8000/).

```sh
python -m http.server 8000 --bind 127.0.0.1 --directory "MBBS intern"
```

Bootstrap and the embedded Google map load from external services. Use an internet connection to view the full layout.

## Design and implementation

- [Page structure](MBBS%20intern/index.html) — Bootstrap navigation, destination choices, admissions content, form controls and a map.
- [Visual design](MBBS%20intern/style.css) — custom styling for the dark theme and content sections.
- [Responsive layout](MBBS%20intern/media.css) — screen-specific adjustments for smaller devices.

## Review the user journey

Start at the navigation bar, compare destinations and follow the admissions information to the enquiry form. Repeat at phone width to check how the grid and form fields adapt.

## Integration status

The form is a front-end prototype. Use fictional inputs only. The repository includes a JavaScript validation function but no server-side enquiry handler. The analytics snippet contains a placeholder tracking ID.
