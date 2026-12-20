# Odoo 20 Mixins Guide

Guide for using Odoo 20 mixins: mail.thread, activities, email aliases, and other useful mixins.

## Table of Contents
- [Messaging Features](#messaging-features)
- [Activities](#activities)
- [Email Aliases](#email-aliases)
- [UTM Mixin](#utm-mixin)
- [Website Mixins](#website-mixins)
- [Rating Mixin](#rating-mixin)
- [Portal Access](#portal-access)

---

## Messaging Features

### Basic Messaging Integration

Add `mail.thread` mixin to your model:

```python
class BusinessTrip(models.Model):
    _name = 'business.trip'
    _inherit = ['mail.thread']
    _description = 'Business Trip'

    name = fields.Char()
    partner_id = fields.Many2one('res.partner', 'Responsible')
    guest_ids = fields.Many2many('res.partner', string='Participants')
```

Add chatter to form view:

```xml
<form string="Business Trip">
    <!-- Your form fields here -->
    <chatter open_attachments="True"/>
</form>
```

### Chatter Options

| Option | Description |
|--------|-------------|
| `open_attachments` | Shows attachment section expanded |
| `reload_on_attachment` | Reload form on attachment change |
| `reload_on_follower` | Reload form on follower update |
| `reload_on_post` | Reload form on message post |

---

### Posting Messages

#### message_post

Post a new message in an existing thread:

```python
record.message_post(
    body='This is a message',
    subject='Subject',
    message_type='notification',
    subtype_xmlid='mail.mt_comment',
)
```

**Parameters**:
- `body` (str | Markup): Message body (escaped if str, use Markup for HTML)
- `subject` (str): Message subject
- `message_type` (str): `notification`, `comment`, `email`
- `subtype_xmlid` (str) or `subtype_id` (int): Message subtype; the XML ID takes precedence
- `parent_id` (int): Reply to message
- `attachments` (list): List of `(name, content)` tuples
- `**kwargs`: Extra mail.message field values

#### message_post_with_source

Pass a QWeb view or a `mail.template` as a record or XML ID:

```python
record.message_post_with_source(
    'my_module.my_template',
    render_values={'val': value},
)

record.message_post_with_source(self.env.ref('my_module.my_email_template'))
```

Odoo 20 mail templates support `partner_cc`. Generated report attachments use raw binary values through `BinaryBytes`/`raw`-style content, not base64 strings. Custom code that consumes rendered template attachments should expect raw content-like values and only base64-encode at the boundary that requires it.

---

### Receiving Messages

#### message_new

Called when new email arrives for an alias:

```python
def message_new(self, msg_dict, custom_values=None):
    # Extract data from email
    name = msg_dict.get('subject', 'New')
    # Create record
    return super().message_new(msg_dict, {
        'name': name,
        **(custom_values or {}),
    })
```

#### message_update

Called when email reply arrives:

```python
def message_update(self, msg_dict, update_vals=None):
    # Update record from email
    return super().message_update(msg_dict, {
        'description': msg_dict.get('body'),
        **(update_vals or {}),
    })
```

---

### Followers Management

#### message_subscribe

Subscribe partners by `res.partner` ID:

```python
# Subscribe partners
record.message_subscribe(partner_ids=[pid1, pid2])

# With specific subtypes
record.message_subscribe(
    partner_ids=[pid1],
    subtype_ids=[subtype_id],
)
```

#### message_unsubscribe

Remove followers:

```python
# Unsubscribe partners
record.message_unsubscribe(partner_ids=[pid1, pid2])

# Unsubscribe current user
record.message_unsubscribe(partner_ids=[self.env.user.partner_id.id])
```

---

### Logging Changes (Tracking)

Enable field tracking in `mail.thread`:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.thread']

    name = fields.Char(tracking=True)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('done', 'Done'),
    ], tracking=True)

    # Track changes in relational field
    partner_id = fields.Many2one('res.partner', tracking=1)
```

Use `tracking=True` or an integer sequence to order changes. Tracking `partner_id` logs a change of partner, not edits to the partner's name.

In Odoo 20, `mail.thread` inherits `mail.track.mixin` and generates tracking messages without separate `mail.tracking.value` records by default. Reports that query those records require the `mail_tracking` addon.

For outgoing email auditing, `mail.mail` keeps the source body in `body_html`; `body_content` is computed from that source. If you customize delivery or audit outgoing mail, preserve that distinction instead of writing both fields independently.

---

## Activities

### mail.activity.mixin

Add activity support:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.thread', 'mail.activity.mixin']

    name = fields.Char()
```

### Activity Methods

```python
activities = record.activity_schedule(
    'mail.mail_activity_data_todo',
    user_id=user.id,
    summary='Review this',
)

# Later, complete only the scheduled activities
if activities:
    activities.action_feedback(feedback='Completed')
```

Use `activities.action_done()` instead for completion without feedback. Either method deletes or archives the activity. Scheduling returns `False` when `mail_activity_automation_skip` is set.

For a role-only activity, pass `role_id=role.id, user_id=False`. Otherwise the activity type's `default_user_id` can assign an individual as well. Activity types can also specify `default_role_id`.

---

## Email Aliases

### mail.alias.mixin

The mixin supplies `alias_id`. Set the required `alias_model_id` even on an empty recordset: Odoo creates the alias before its owner, then calls the hook again on the saved record. To receive mail for `my.model`, configure an alias domain and supply a unique `alias_name` when creating the owner.

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.alias.mixin', 'mail.thread']

    name = fields.Char()

    def _alias_get_creation_values(self):
        values = super()._alias_get_creation_values()
        values['alias_model_id'] = self.env['ir.model']._get_id(self._name)
        return values
```

Alternatively, define a standalone alias for a `mail.thread` model. `alias_defaults` is text containing a Python dictionary literal:

```xml
<record id="my_alias" model="mail.alias">
    <field name="alias_name">my-model</field>
    <field name="alias_model_id" ref="model_my_model"/>
    <field name="alias_defaults">{'name': 'New'}</field>
</record>
```

---

## UTM Mixin

### utm.mixin

Add campaign tracking:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['utm.mixin']

    name = fields.Char()
```

The mixin provides `campaign_id`, `source_id` and `medium_id`.

---

## Website Mixins

### website.published.mixin

The mixin provides `is_published` and `website_published`:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['website.published.mixin']

    name = fields.Char()
```

### website.seo.metadata

The mixin provides translatable `website_meta_title` and `website_meta_description` fields:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['website.seo.metadata']

    name = fields.Char()
```

---

## Rating Mixin

### rating.mixin

Depend on `rating`. Its `rating.mixin` already inherits `mail.thread` and uses `partner_id` by default for the customer:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['rating.mixin']

    name = fields.Char()
    partner_id = fields.Many2one('res.partner')
```

### Rating Methods

Pass a `mail.template` for the target model. For a `project.task`, check that `task._rating_get_partner()` has an email address. Odoo falls back to the project customer only when the task has no customer.

```python
template = self.env.ref('project.rating_project_request_email_template')
task.rating_send_request(template, force_send=False)
stats = task.rating_get_stats()  # avg, total, percent
avg_rating = stats['avg']
```

---

## Portal Access

### portal.mixin

Define the URL for a matching controller route that checks record access or validates the access token:

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['portal.mixin']

    name = fields.Char()
    partner_id = fields.Many2one('res.partner', 'Customer')

    def _compute_access_url(self):
        super()._compute_access_url()
        for record in self:
            record.access_url = '/my/model/%s' % record.id
```

Use `record.get_portal_url()` for a link. Leave `_get_access_action()` inherited: it returns an action dictionary (such as `ir.actions.act_url`) or delegates to the backend, not an action record.

---

## References

- [Odoo 20 mixins](https://www.odoo.com/documentation/20.0/developer/reference/backend/mixins.html)
- Source: `addons/mail/models/mail_thread.py`, `addons/mail/models/mail_alias_mixin_optional.py`, `addons/rating/models/rating_mixin.py`, `addons/portal/models/portal_mixin.py`
