-- users テーブル
CREATE TABLE users (
  id UUID PRIMARY KEY NOT NULL,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  role VARCHAR(50) DEFAULT 'user',
  created_at TIMESTAMP DEFAULT now() NOT NULL,
  updated_at TIMESTAMP DEFAULT now() NOT NULL
);

INSERT INTO users (id, name, email, password_hash) VALUES
  ('00000000-0000-0000-0000-000000000001', '山田 太郎', 'yamada@example.com', 'hash1'),
  ('00000000-0000-0000-0000-000000000002', '佐藤 花子', 'sato@example.com', 'hash2'),
  ('00000000-0000-0000-0000-000000000003', '鈴木 一郎', 'suzuki@example.com', 'hash3');

-- job_roles テーブル
CREATE TABLE job_roles (
  id SERIAL PRIMARY KEY NOT NULL,
  name VARCHAR(100) UNIQUE NOT NULL
);

INSERT INTO job_roles (name) VALUES
  ('営業'),
  ('マーケティング'),
  ('プロダクトマネージャー');

-- user_job_roles テーブル
CREATE TABLE user_job_roles (
  user_id UUID NOT NULL,
  job_role_id INT NOT NULL,
  assigned_at TIMESTAMP DEFAULT now(),
  PRIMARY KEY (user_id, job_role_id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (job_role_id) REFERENCES job_roles(id)
);

INSERT INTO user_job_roles (user_id, job_role_id) VALUES
  ('00000000-0000-0000-0000-000000000001', 1),
  ('00000000-0000-0000-0000-000000000002', 2),
  ('00000000-0000-0000-0000-000000000003', 3);

-- courses テーブル
CREATE TABLE courses (
  id SERIAL PRIMARY KEY NOT NULL,
  title VARCHAR(255) NOT NULL,
  tool_name VARCHAR(100) NOT NULL,
  video_url TEXT,
  description TEXT,
  created_at TIMESTAMP DEFAULT now() NOT NULL
);

INSERT INTO courses (title, tool_name, video_url) VALUES
  ('ChatGPT 入門', 'ChatGPT', 'https://example.com/chatgpt'),
  ('Copilot の使い方', 'Copilot', 'https://example.com/copilot'),
  ('Notion AI 実践', 'Notion AI', 'https://example.com/notionai');

-- assignments テーブル
CREATE TABLE assignments (
  id SERIAL PRIMARY KEY NOT NULL,
  job_role_id INT NOT NULL REFERENCES job_roles(id),
  title VARCHAR(255) NOT NULL,
  description TEXT,
  sample_prompt TEXT,
  created_at TIMESTAMP DEFAULT now()
);

INSERT INTO assignments (job_role_id, title) VALUES
  (1, '営業メール作成'),
  (2, '広告コピー作成'),
  (3, '市場調査プロンプト設計');

-- submissions テーブル
CREATE TABLE submissions (
  id SERIAL PRIMARY KEY NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  assignment_id INT NOT NULL REFERENCES assignments(id),
  content_url TEXT NOT NULL,
  feedback TEXT,
  reviewed_by UUID REFERENCES users(id),
  reviewed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT now() NOT NULL
);

INSERT INTO submissions (user_id, assignment_id, content_url) VALUES
  ('00000000-0000-0000-0000-000000000001', 1, 'https://example.com/output1'),
  ('00000000-0000-0000-0000-000000000002', 2, 'https://example.com/output2'),
  ('00000000-0000-0000-0000-000000000003', 3, 'https://example.com/output3');

-- badges テーブル
CREATE TABLE badges (
  id SERIAL PRIMARY KEY NOT NULL,
  name VARCHAR(100) NOT NULL,
  level INT,
  icon_url TEXT
);

INSERT INTO badges (name, level) VALUES
  ('初級AI活用者', 1),
  ('中級AI活用者', 2),
  ('上級AI活用者', 3);

-- user_badges テーブル
CREATE TABLE user_badges (
  user_id UUID NOT NULL REFERENCES users(id),
  badge_id INT NOT NULL REFERENCES badges(id),
  granted_at TIMESTAMP DEFAULT now() NOT NULL,
  PRIMARY KEY (user_id, badge_id)
);

INSERT INTO user_badges (user_id, badge_id) VALUES
  ('00000000-0000-0000-0000-000000000001', 1),
  ('00000000-0000-0000-0000-000000000002', 2),
  ('00000000-0000-0000-0000-000000000003', 3);

-- templates テーブル
CREATE TABLE templates (
  id SERIAL PRIMARY KEY NOT NULL,
  job_role_id INT NOT NULL REFERENCES job_roles(id),
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  is_public BOOLEAN DEFAULT TRUE,
  created_by UUID NOT NULL REFERENCES users(id),
  created_at TIMESTAMP DEFAULT now()
);

INSERT INTO templates (job_role_id, title, content, created_by) VALUES
  (1, '営業向け提案テンプレート', '提案内容...', '00000000-0000-0000-0000-000000000001'),
  (2, 'SNS広告文例', '広告文テンプレート...', '00000000-0000-0000-0000-000000000002'),
  (3, 'PMの週次報告用プロンプト', '報告テンプレート...', '00000000-0000-0000-0000-000000000003');

-- reminders テーブル
CREATE TABLE reminders (
  id SERIAL PRIMARY KEY NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  message TEXT NOT NULL,
  delivery_time TIMESTAMP NOT NULL,
  sent BOOLEAN DEFAULT FALSE
);

INSERT INTO reminders (user_id, message, delivery_time) VALUES
  ('00000000-0000-0000-0000-000000000001', '学習を再開しましょう', now() + interval '1 day'),
  ('00000000-0000-0000-0000-000000000002', '演習課題に取り組みましょう', now() + interval '2 day'),
  ('00000000-0000-0000-0000-000000000003', 'チェックインをお忘れなく', now() + interval '3 day');

-- checkins テーブル
CREATE TABLE checkins (
  id SERIAL PRIMARY KEY NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  comment TEXT,
  created_at TIMESTAMP DEFAULT now() NOT NULL
);

INSERT INTO checkins (user_id, comment) VALUES
  ('00000000-0000-0000-0000-000000000001', '順調です'),
  ('00000000-0000-0000-0000-000000000002', '課題が難しいです'),
  ('00000000-0000-0000-0000-000000000003', '次に進みます');

-- peer_reviews テーブル
CREATE TABLE peer_reviews (
  id SERIAL PRIMARY KEY NOT NULL,
  submission_id INT NOT NULL REFERENCES submissions(id),
  reviewer_id UUID NOT NULL REFERENCES users(id),
  comment TEXT,
  liked BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT now() NOT NULL
);

INSERT INTO peer_reviews (submission_id, reviewer_id, comment, liked) VALUES
  (1, '00000000-0000-0000-0000-000000000002', 'とても参考になりました', TRUE),
  (2, '00000000-0000-0000-0000-000000000003', '構成がわかりやすいです', TRUE),
  (3, '00000000-0000-0000-0000-000000000001', '改善点があります', FALSE);
