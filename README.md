I'll give you a complete, detailed explanation of Sequelize ORM with Node.js, including MySQL integration. Let me break this down thoroughly.
### Why Use Sequelize?
- **Database Agnostic**: Works with PostgreSQL, MySQL, SQLite, etc.
- **Security**: Built-in protection against SQL injection
- **Productivity**: Write JavaScript instead of SQL
- **Migrations**: Version control for your database schema
- **Relationships**: Easy handling of table relationships

## Complete Setup & Configuration

### 1. Installation
```bash
npm install sequelize mysql2
# or for other databases:
npm install sequelize pg pg-hstore # PostgreSQL
npm install sequelize sqlite3 # SQLite
```

### 2. Basic Database Connection
```javascript
const { Sequelize, DataTypes } = require('sequelize');

// Method 1: Connection URI
const sequelize = new Sequelize('mysql://user:pass@localhost:3306/dbname');

// Method 2: Connection object (Recommended)
const sequelize = new Sequelize({
  database: 'your_database',
  username: 'your_username',
  password: 'your_password',
  host: 'localhost',
  dialect: 'mysql', // or 'postgres', 'sqlite', etc.
  port: 3306,
  pool: {
    max: 10,
    min: 0,
    acquire: 30000,
    idle: 10000
  },
  logging: console.log, // Set to false to disable SQL query logging
});

// Test connection
async function testConnection() {
  try {
    await sequelize.authenticate();
    console.log('Database connection established successfully.');
  } catch (error) {
    console.error('Unable to connect to the database:', error);
  }
}

testConnection();
```

## Defining Models (Database Tables)

### Basic Model Structure
```javascript
const User = sequelize.define('User', {
  // Model attributes
  id: {
    type: DataTypes.INTEGER,
    primaryKey: true,
    autoIncrement: true
  },
  firstName: {
    type: DataTypes.STRING,
    allowNull: false,
    validate: {
      notEmpty: true,
      len: [2, 50]
    }
  },
  lastName: {
    type: DataTypes.STRING,
    allowNull: false
  },
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true,
    validate: {
      isEmail: true
    }
  },
  age: {
    type: DataTypes.INTEGER,
    validate: {
      min: 0,
      max: 150
    }
  },
  isActive: {
    type: DataTypes.BOOLEAN,
    defaultValue: true
  },
  createdAt: {
    type: DataTypes.DATE,
    defaultValue: DataTypes.NOW
  }
}, {
  // Model options
  tableName: 'users', // Custom table name
  timestamps: true, // Adds createdAt and updatedAt automatically
  underscored: true, // Converts camelCase to snake_case
});

// Sync model with database (creates table)
async function syncModels() {
  await User.sync({ force: false }); // force: true drops table if exists
  console.log('User model synced with database');
}
```

## Data Types in Sequelize

```javascript
const Product = sequelize.define('Product', {
  // String types
  name: DataTypes.STRING, // VARCHAR(255)
  description: DataTypes.TEXT, // TEXT
  code: DataTypes.STRING(100), // VARCHAR(100)
  
  // Numeric types
  price: DataTypes.DECIMAL(10, 2), // DECIMAL(10,2)
  quantity: DataTypes.INTEGER,
  weight: DataTypes.FLOAT,
  
  // Boolean
  inStock: DataTypes.BOOLEAN,
  
  // Date/Time
  manufactureDate: DataTypes.DATE,
  expiryDate: DataTypes.DATEONLY,
  availableTime: DataTypes.TIME,
  
  // Special types
  metadata: DataTypes.JSON,
  tags: DataTypes.ARRAY(DataTypes.STRING), // PostgreSQL only
  image: DataTypes.BLOB,
  
  // Enums
  status: DataTypes.ENUM('active', 'inactive', 'pending'),
  size: DataTypes.ENUM('S', 'M', 'L', 'XL')
});
```

## CRUD Operations - Complete Examples

### CREATE Operations
```javascript
// Create a single record
const newUser = await User.create({
  firstName: 'John',
  lastName: 'Doe',
  email: 'john.doe@example.com',
  age: 30
});

// Create multiple records
const users = await User.bulkCreate([
  { firstName: 'Alice', lastName: 'Smith', email: 'alice@example.com' },
  { firstName: 'Bob', lastName: 'Johnson', email: 'bob@example.com' }
]);

// Create or find
const [user, created] = await User.findOrCreate({
  where: { email: 'john@example.com' },
  defaults: {
    firstName: 'John',
    lastName: 'Doe'
  }
});
```

### READ Operations
```javascript
// Find all records
const allUsers = await User.findAll();

// Find with conditions
const activeUsers = await User.findAll({
  where: {
    isActive: true,
    age: {
      [Sequelize.Op.gte]: 18 // age >= 18
    }
  }
});

// Find one record
const user = await User.findOne({
  where: { email: 'john@example.com' }
});

// Find by primary key
const userById = await User.findByPk(1);

// Complex queries
const users = await User.findAll({
  where: {
    [Sequelize.Op.or]: [
      { firstName: 'John' },
      { lastName: 'Doe' }
    ],
    age: {
      [Sequelize.Op.between]: [20, 40]
    }
  },
  order: [['createdAt', 'DESC']],
  limit: 10,
  offset: 0
});
```

### UPDATE Operations
```javascript
// Update single record
await User.update(
  { isActive: false },
  { where: { id: 1 } }
);

// Update and get updated record
const user = await User.findByPk(1);
await user.update({ firstName: 'Jonathan' });

// Increment/Decrement
await User.increment('age', { by: 1, where: { id: 1 } });
await User.decrement('loginCount', { by: 1, where: { id: 1 } });
```

### DELETE Operations
```javascript
// Delete single record
await User.destroy({ where: { id: 1 } });

// Delete multiple records
await User.destroy({ 
  where: { 
    isActive: false 
  } 
});

// Delete all records (be careful!)
await User.destroy({ truncate: true });
```

## Query Operators

```javascript
const { Op } = require('sequelize');

// Comparison operators
await User.findAll({
  where: {
    age: {
      [Op.gt]: 18,  // greater than
      [Op.gte]: 18, // greater than or equal
      [Op.lt]: 65,  // less than
      [Op.lte]: 65, // less than or equal
      [Op.ne]: 30   // not equal
    }
  }
});

// Logical operators
await User.findAll({
  where: {
    [Op.and]: [{ isActive: true }, { age: { [Op.gte]: 18 } }],
    [Op.or]: [{ firstName: 'John' }, { firstName: 'Jane' }],
    [Op.not]: { isActive: false }
  }
});

// Other operators
await User.findAll({
  where: {
    email: {
      [Op.like]: '%@gmail.com',    // ends with @gmail.com
      [Op.notLike]: '%@test.com'   // not ends with @test.com
    },
    id: {
      [Op.in]: [1, 2, 3],          // id IN (1,2,3)
      [Op.notIn]: [4, 5, 6]        // id NOT IN (4,5,6)
    },
    age: {
      [Op.between]: [18, 65]       // age BETWEEN 18 AND 65
    }
  }
});
```

## Associations (Relationships)

### One-to-Many Relationship
```javascript
// User has many Posts
const User = sequelize.define('User', {
  name: DataTypes.STRING
});

const Post = sequelize.define('Post', {
  title: DataTypes.STRING,
  content: DataTypes.TEXT
});

// Define associations
User.hasMany(Post, {
  foreignKey: 'authorId',
  as: 'posts'
});
Post.belongsTo(User, {
  foreignKey: 'authorId',
  as: 'author'
});

// Usage
const userWithPosts = await User.findByPk(1, {
  include: [{
    model: Post,
    as: 'posts'
  }]
});

const postWithAuthor = await Post.findByPk(1, {
  include: [{
    model: User,
    as: 'author'
  }]
});
```

### Many-to-Many Relationship
```javascript
// Post has many Tags, Tag has many Posts
const Post = sequelize.define('Post', {
  title: DataTypes.STRING
});

const Tag = sequelize.define('Tag', {
  name: DataTypes.STRING
});

// Through table will be created automatically
Post.belongsToMany(Tag, { 
  through: 'PostTags',
  as: 'tags'
});
Tag.belongsToMany(Post, { 
  through: 'PostTags',
  as: 'posts'
});

// Usage
const post = await Post.findByPk(1, {
  include: [{
    model: Tag,
    as: 'tags'
  }]
});

// Add tags to post
await post.addTags([1, 2, 3]);
```

## Advanced Querying

### Eager Loading with Conditions
```javascript
const usersWithActivePosts = await User.findAll({
  include: [{
    model: Post,
    as: 'posts',
    where: {
      isPublished: true
    },
    required: false // LEFT JOIN instead of INNER JOIN
  }],
  where: {
    isActive: true
  }
});
```

### Aggregations and Grouping
```javascript
// Count
const userCount = await User.count();
const activeUserCount = await User.count({ 
  where: { isActive: true } 
});

// Sum, Average, etc.
const totalAge = await User.sum('age');
const averageAge = await User.average('age');

// Group by
const usersByStatus = await User.findAll({
  attributes: [
    'isActive',
    [sequelize.fn('COUNT', sequelize.col('id')), 'userCount']
  ],
  group: ['isActive']
});
```

### Raw Queries (When You Need SQL Power)
```javascript
// Raw query with replacements
const [results, metadata] = await sequelize.query(
  'SELECT * FROM users WHERE age > :minAge AND is_active = :isActive',
  {
    replacements: { minAge: 18, isActive: true },
    type: sequelize.QueryTypes.SELECT
  }
);

// Raw query with model mapping
const users = await sequelize.query(
  'SELECT * FROM users WHERE created_at > NOW() - INTERVAL 7 DAY',
  {
    model: User,
    mapToModel: true
  }
);
```

## Migrations

### Creating Migrations
```bash
npx sequelize-cli migration:generate --name create-users-table
```

### Migration File Example
```javascript
// migrations/XXXXXXXXXXXXXX-create-users-table.js
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('Users', {
      id: {
        allowNull: false,
        autoIncrement: true,
        primaryKey: true,
        type: Sequelize.INTEGER
      },
      firstName: {
        type: Sequelize.STRING,
        allowNull: false
      },
      lastName: {
        type: Sequelize.STRING,
        allowNull: false
      },
      email: {
        type: Sequelize.STRING,
        allowNull: false,
        unique: true
      },
      createdAt: {
        allowNull: false,
        type: Sequelize.DATE
      },
      updatedAt: {
        allowNull: false,
        type: Sequelize.DATE
      }
    });

    // Add index
    await queryInterface.addIndex('Users', ['email']);
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('Users');
  }
};
```

## Hooks (Lifecycle Events)

```javascript
const User = sequelize.define('User', {
  email: DataTypes.STRING,
  password: DataTypes.STRING
}, {
  hooks: {
    beforeCreate: async (user) => {
      // Hash password before creating user
      user.password = await hashPassword(user.password);
    },
    beforeUpdate: async (user) => {
      // Hash password if it changed
      if (user.changed('password')) {
        user.password = await hashPassword(user.password);
      }
    },
    afterCreate: (user) => {
      // Send welcome email
      sendWelcomeEmail(user.email);
    },
    beforeBulkCreate: (users) => {
      // Process multiple users
      users.forEach(user => {
        user.email = user.email.toLowerCase();
      });
    }
  }
});
```

## Scopes and Reusable Query Logic

```javascript
const User = sequelize.define('User', {
  name: DataTypes.STRING,
  email: DataTypes.STRING,
  isActive: DataTypes.BOOLEAN,
  age: DataTypes.INTEGER
}, {
  defaultScope: {
    where: { isActive: true }
  },
  scopes: {
    active: {
      where: { isActive: true }
    },
    olderThan: (age) => ({
      where: {
        age: {
          [Op.gt]: age
        }
      }
    }),
    withEmail: {
      include: [{
        model: Email,
        as: 'emails'
      }]
    }
  }
});

// Usage
const activeUsers = await User.scope('active').findAll();
const adults = await User.scope('olderThan', 18).findAll();
const activeAdults = await User.scope(['active', 'olderThan:18']).findAll();
```

## Complete Example: Blog Application

```javascript
const { Sequelize, DataTypes, Op } = require('sequelize');

const sequelize = new Sequelize('mysql://user:pass@localhost:3306/blog_db');

// Models
const User = sequelize.define('User', {
  id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true },
  username: { type: DataTypes.STRING, unique: true, allowNull: false },
  email: { type: DataTypes.STRING, unique: true, allowNull: false },
  bio: DataTypes.TEXT
});

const Post = sequelize.define('Post', {
  id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true },
  title: { type: DataTypes.STRING, allowNull: false },
  content: { type: DataTypes.TEXT, allowNull: false },
  published: { type: DataTypes.BOOLEAN, defaultValue: false }
});

const Comment = sequelize.define('Comment', {
  id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true },
  content: { type: DataTypes.TEXT, allowNull: false }
});

// Associations
User.hasMany(Post, { foreignKey: 'authorId', as: 'posts' });
Post.belongsTo(User, { foreignKey: 'authorId', as: 'author' });

Post.hasMany(Comment, { foreignKey: 'postId', as: 'comments' });
Comment.belongsTo(Post, { foreignKey: 'postId', as: 'post' });

User.hasMany(Comment, { foreignKey: 'authorId', as: 'comments' });
Comment.belongsTo(User, { foreignKey: 'authorId', as: 'author' });

// Usage examples
async function blogExamples() {
  // Sync all models
  await sequelize.sync();
  
  // Create user with posts
  const user = await User.create({
    username: 'johndoe',
    email: 'john@example.com',
    bio: 'Software developer and blogger'
  });
  
  const post = await Post.create({
    title: 'My First Post',
    content: 'This is the content of my first post.',
    published: true,
    authorId: user.id
  });
  
  // Find posts with authors and comments
  const posts = await Post.findAll({
    where: { published: true },
    include: [
      { model: User, as: 'author' },
      { 
        model: Comment, 
        as: 'comments',
        include: [{ model: User, as: 'author' }]
      }
    ],
    order: [['createdAt', 'DESC']]
  });
  
  return posts;
}
```

## MySQL-Specific Features

### MySQL Connection Options
```javascript
const sequelize = new Sequelize({
  dialect: 'mysql',
  database: 'your_db',
  username: 'root',
  password: 'password',
  host: 'localhost',
  port: 3306,
  dialectOptions: {
    // MySQL specific options
    charset: 'utf8mb4',
    collate: 'utf8mb4_unicode_ci',
    connectTimeout: 60000,
    decimalNumbers: true,
    // SSL options if needed
    ssl: process.env.DB_SSL ? {
      rejectUnauthorized: false
    } : false
  },
  timezone: '+05:30', // Your timezone
  pool: {
    max: 20,
    min: 5,
    acquire: 60000,
    idle: 10000
  }
});
```

### MySQL Storage Engines
```javascript
// In migrations
await queryInterface.createTable('Users', {
  // columns
}, {
  engine: 'InnoDB', // or 'MyISAM'
  charset: 'utf8mb4',
  collate: 'utf8mb4_unicode_ci'
});
```

## Error Handling

```javascript
async function databaseOperations() {
  try {
    const user = await User.create({
      firstName: 'John',
      email: 'invalid-email' // This will fail validation
    });
  } catch (error) {
    if (error.name === 'SequelizeValidationError') {
      console.log('Validation errors:', error.errors.map(e => e.message));
    } else if (error.name === 'SequelizeUniqueConstraintError') {
      console.log('Duplicate entry:', error.errors);
    } else if (error.name === 'SequelizeDatabaseError') {
      console.log('Database error:', error.message);
    } else {
      console.log('Unknown error:', error);
    }
  }
}

// Transaction handling
async function transferMoney(fromUserId, toUserId, amount) {
  const transaction = await sequelize.transaction();
  
  try {
    const fromUser = await User.decrement('balance', {
      by: amount,
      where: { id: fromUserId },
      transaction
    });
    
    const toUser = await User.increment('balance', {
      by: amount,
      where: { id: toUserId },
      transaction
    });
    
    await transaction.commit();
    return { success: true };
  } catch (error) {
    await transaction.rollback();
    return { success: false, error: error.message };
  }
}
