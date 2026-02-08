# 🗄️ How to Create a Database in Supabase

## Table of Contents
- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Step 1: Create a Supabase Project](#step-1-create-a-supabase-project)
- [Step 2: Access the SQL Editor](#step-2-access-the-sql-editor)
- [Step 3: Create Your Database Schema](#step-3-create-your-database-schema)
- [Step 4: Set Up Row Level Security (RLS)](#step-4-set-up-row-level-security-rls)
- [Step 5: Get Your API Keys](#step-5-get-your-api-keys)
- [Step 6: Connect to Your Database](#step-6-connect-to-your-database)
- [Best Practices](#best-practices)
- [Common Use Cases](#common-use-cases)

---

## Introduction

Supabase is an open-source Firebase alternative that provides a PostgreSQL database with a RESTful API, real-time subscriptions, authentication, and storage. This guide will walk you through creating and setting up a database in Supabase.

---

## Prerequisites

Before you begin, make sure you have:
- A Supabase account (sign up at [supabase.com](https://supabase.com))
- Basic understanding of SQL
- (Optional) Node.js installed if you plan to use the JavaScript client

---

## Step 1: Create a Supabase Project

1. **Log in to Supabase Dashboard**
   - Go to [app.supabase.com](https://app.supabase.com)
   - Sign in with your account

2. **Create a New Project**
   - Click on **"New Project"**
   - Fill in the project details:
     - **Name**: Choose a descriptive name for your project
     - **Database Password**: Create a strong password (save this securely!)
     - **Region**: Select the region closest to your users
     - **Pricing Plan**: Choose Free or Pro based on your needs

3. **Wait for Project Initialization**
   - The project takes 1-2 minutes to set up
   - You'll see a progress indicator during setup

---

## Step 2: Access the SQL Editor

Once your project is ready:

1. Navigate to the **SQL Editor** in the left sidebar
2. You can write and execute SQL queries directly here
3. Supabase provides starter templates for common use cases

---

## Step 3: Create Your Database Schema

### Example: Creating a User Profiles Table

Here's a complete example of creating a profiles table with proper constraints:

```sql
-- Create a table for public profiles
CREATE TABLE profiles (
  id UUID REFERENCES auth.users NOT NULL PRIMARY KEY,
  updated_at TIMESTAMP WITH TIME ZONE,
  username TEXT UNIQUE,
  full_name TEXT,
  avatar_url TEXT,
  website TEXT,
  
  CONSTRAINT username_length CHECK (char_length(username) >= 3)
);

-- Create an index for faster queries
CREATE INDEX profiles_username_idx ON profiles(username);

-- Add a trigger to automatically update the updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### Key Components Explained:

- **UUID**: Uses Supabase's built-in authentication user IDs
- **REFERENCES auth.users**: Creates a foreign key relationship with Supabase Auth
- **UNIQUE**: Ensures usernames are unique across all users
- **CHECK constraint**: Validates that usernames are at least 3 characters
- **Indexes**: Improve query performance on frequently searched columns
- **Triggers**: Automatically update timestamps on record changes

---

## Step 4: Set Up Row Level Security (RLS)

Row Level Security ensures users can only access data they're authorized to see. This is **critical** for security.

```sql
-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Policy: Anyone can view public profiles
CREATE POLICY "Public profiles are viewable by everyone"
  ON profiles
  FOR SELECT
  USING (true);

-- Policy: Users can insert their own profile
CREATE POLICY "Users can insert their own profile"
  ON profiles
  FOR INSERT
  WITH CHECK ((SELECT auth.uid()) = id);

-- Policy: Users can update their own profile
CREATE POLICY "Users can update own profile"
  ON profiles
  FOR UPDATE
  USING ((SELECT auth.uid()) = id);

-- Policy: Users can delete their own profile
CREATE POLICY "Users can delete own profile"
  ON profiles
  FOR DELETE
  USING ((SELECT auth.uid()) = id);
```

### RLS Policy Breakdown:

- **SELECT policy**: Allows anyone to read all profiles (public data)
- **INSERT policy**: Only allows users to create their own profile
- **UPDATE policy**: Only allows users to modify their own profile
- **DELETE policy**: Only allows users to delete their own profile
- **auth.uid()**: Returns the currently authenticated user's ID

---

## Step 5: Get Your API Keys

1. Go to **Settings** → **API** in your Supabase dashboard
2. You'll find two important keys:

   - **`anon` (public) key**: Safe to use in client-side code
   - **`service_role` key**: **Never expose this!** Use only in server-side code

3. Also note your **Project URL**: `https://your-project-ref.supabase.co`

---

## Step 6: Connect to Your Database

### Using JavaScript/TypeScript

Install the Supabase client:

```bash
npm install @supabase/supabase-js
```

Initialize the client:

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = 'https://your-project-ref.supabase.co'
const supabaseAnonKey = 'your-anon-key'

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

### Example: Insert Data

```javascript
// Insert a new profile
const { data, error } = await supabase
  .from('profiles')
  .insert([
    {
      id: user.id,
      username: 'johndoe',
      full_name: 'John Doe',
      avatar_url: 'https://example.com/avatar.jpg'
    }
  ])
  .select()

if (error) console.error('Error inserting data:', error)
else console.log('Profile created:', data)
```

### Example: Query Data

```javascript
// Fetch all profiles
const { data, error } = await supabase
  .from('profiles')
  .select('*')

// Fetch a specific profile
const { data, error } = await supabase
  .from('profiles')
  .select('*')
  .eq('username', 'johndoe')
  .single()
```

### Example: Update Data

```javascript
const { data, error } = await supabase
  .from('profiles')
  .update({ full_name: 'Jane Doe' })
  .eq('id', user.id)
  .select()
```

### Example: Delete Data

```javascript
const { error } = await supabase
  .from('profiles')
  .delete()
  .eq('id', user.id)
```

---

## Best Practices

### 1. **Always Enable RLS**
Never leave tables without Row Level Security unless you have a specific reason. Unprotected tables are a major security risk.

### 2. **Use Migrations**
For production applications, use Supabase's migration system:

```bash
# Install Supabase CLI
npm install -g supabase

# Initialize Supabase in your project
supabase init

# Create a new migration
supabase migration new create_profiles_table

# Apply migrations
supabase db push
```

### 3. **Index Frequently Queried Columns**
Add indexes to columns you'll search or filter by often:

```sql
CREATE INDEX profiles_email_idx ON profiles(email);
CREATE INDEX profiles_created_at_idx ON profiles(created_at);
```

### 4. **Use Proper Data Types**
- `UUID` for IDs
- `TIMESTAMP WITH TIME ZONE` for dates/times
- `TEXT` for strings (PostgreSQL optimizes this automatically)
- `JSONB` for flexible structured data

### 5. **Implement Soft Deletes**
Instead of permanently deleting records, mark them as deleted:

```sql
ALTER TABLE profiles ADD COLUMN deleted_at TIMESTAMP WITH TIME ZONE;

-- Update RLS policies to exclude soft-deleted records
CREATE POLICY "Exclude deleted profiles"
  ON profiles
  FOR SELECT
  USING (deleted_at IS NULL);
```

### 6. **Use Database Functions for Complex Logic**
Create reusable database functions:

```sql
CREATE OR REPLACE FUNCTION get_user_profile(user_id UUID)
RETURNS TABLE (
  username TEXT,
  full_name TEXT,
  avatar_url TEXT
) AS $$
BEGIN
  RETURN QUERY
  SELECT p.username, p.full_name, p.avatar_url
  FROM profiles p
  WHERE p.id = user_id AND p.deleted_at IS NULL;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## Common Use Cases

### 1. **User Authentication with Profiles**

```sql
-- Automatically create a profile when a user signs up
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, username, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data->>'username',
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();
```

### 2. **Blog Posts with Authors**

```sql
CREATE TABLE posts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  content TEXT,
  author_id UUID REFERENCES auth.users NOT NULL,
  published BOOLEAN DEFAULT false,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Anyone can read published posts
CREATE POLICY "Published posts are viewable by everyone"
  ON posts FOR SELECT
  USING (published = true);

-- Authors can CRUD their own posts
CREATE POLICY "Authors can manage their own posts"
  ON posts FOR ALL
  USING (auth.uid() = author_id);
```

### 3. **Real-time Subscriptions**

```javascript
// Subscribe to changes in the profiles table
const subscription = supabase
  .channel('profiles-changes')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'profiles'
    },
    (payload) => {
      console.log('Change received!', payload)
    }
  )
  .subscribe()
```

### 4. **File Storage Integration**

```sql
CREATE TABLE documents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users NOT NULL,
  file_name TEXT NOT NULL,
  file_path TEXT NOT NULL,
  file_size INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can manage their own documents"
  ON documents FOR ALL
  USING (auth.uid() = user_id);
```

---

## Additional Resources

- **Official Documentation**: [supabase.com/docs](https://supabase.com/docs)
- **SQL Reference**: [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- **Community**: [Supabase Discord](https://discord.supabase.com)
- **Examples**: [Supabase Examples](https://github.com/supabase/supabase/tree/master/examples)

---

## Troubleshooting

### Common Issues:

1. **"permission denied for table"**
   - Check that RLS policies are correctly configured
   - Verify the user is authenticated

2. **"duplicate key value violates unique constraint"**
   - Ensure unique fields (like username) aren't duplicated
   - Check for existing records before inserting

3. **Slow queries**
   - Add indexes to frequently queried columns
   - Use `EXPLAIN ANALYZE` to identify bottlenecks

4. **Connection issues**
   - Verify your API keys are correct
   - Check that your project URL is correct
   - Ensure your IP isn't blocked (check Supabase dashboard)

---

**Happy building with Supabase! 🚀**