

<h1>🧪 Unit Testing in Django with unittest</h1>

<p>
Unit testing is a crucial part of software development that ensures each component of your application works as expected.
In Django, unit tests help you verify the behavior of models, views, forms, and other components in isolation.
</p>

<h2>1. What is Unit Testing?</h2>

<p>Unit testing is a software testing method where <strong>individual units or components of a software are tested independently</strong>. 
The goal is to validate that each unit performs as designed.</p>

<ul>
    <li><strong>Unit:</strong> The smallest testable part of your application (e.g., a function, a method, a Django model, or a view).</li>
    <li><strong>Test case:</strong> A single scenario that checks whether a unit behaves correctly.</li>
    <li><strong>Test suite:</strong> A collection of multiple test cases that can be run together.</li>
</ul>

<h2>2. How Unit Testing Works in Django</h2>

<p>Django comes with a built-in testing framework that uses Python’s <code>unittest</code> module. The framework allows you to:</p>

<ul>
    <li>Create test classes by inheriting from <code>django.test.TestCase</code>.</li>
    <li>Set up test data in a <code>setUp()</code> method.</li>
    <li>Write individual test methods that check specific functionality.</li>
    <li>Run tests using <code>python manage.py test</code>.</li>
    <li>Get reports on passing, failing, and error tests.</li>
</ul>

<h2>Test Case and Test Suite</h2>

<h3>Test Case</h3>

<p>A test case checks a <strong>single feature or functionality</strong>. For example:</p>


```python

User = get_user_model()

class UserModelTest(TestCase):

    def setUp(self):
        # Create a test user
        self.user = User.objects.create_user(
            email="test@example.com",
            username="testuser",
            password="password123"
        )

    def test_user_email(self):
        # Check if email is stored correctly
        self.assertEqual(self.user.email, "test@example.com")

    def test_user_str(self):
        # Check __str__ method
        self.assertEqual(str(self.user), "testuser")
```

<h3>Test Suite</h3>

<p>A test suite is a <strong>collection of test cases</strong> that can be executed together. Django automatically collects all test cases from apps when you run:</p>

```bash
python manage.py test
```

<h2>Example: Testing a Django View</h2>

```python
from django.test import TestCase, Client
from django.urls import reverse
from django.contrib.auth import get_user_model

User = get_user_model()

class LoginViewTest(TestCase):

    def setUp(self):
        self.user = User.objects.create_user(
            email="user@example.com",
            username="testuser",
            password="testpass"
        )
        self.client = Client()

    def test_login_success(self):
        response = self.client.post(reverse("login"), {
            "email": "user@example.com",
            "password": "testpass"
        }, follow=True)
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "Welcome back, testuser!")
        self.assertTrue(response.context['user'].is_authenticated)

    def test_login_invalid(self):
        response = self.client.post(reverse("login"), {
            "email": "user@example.com",
            "password": "wrongpass"
        }, follow=True)
        self.assertContains(response, "Invalid email or password.")
        self.assertFalse(response.context['user'].is_authenticated)
```


