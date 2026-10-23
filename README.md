# django-free-tools (Django template tags)

A landing page for free image tools.

## Decisions

**Use the provider's snippet unchanged.** The script tag and the attribution line stay exactly as supplied.

**Keep the referral code in one place.** `{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

**Be upfront about limits.** Read the provider's terms.

**Small.** The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.

## Using it

- [ ] Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- [ ] Set `FACESEEK_REF = "YOURCODE"` in settings.
- [ ] `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Open questions

- Class-based view example
- Admin-editable referral code
- Wagtail block

## Related

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT
