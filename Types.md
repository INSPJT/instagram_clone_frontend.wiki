```
type Comment = {
  id: number;
  author: User;
  isLike: boolean;
  likeLength: number;
  replyLength: number;
  created: Date;
};

type User = {
  id: number;
  name: string;
  image: string;
  follow: boolean;
};

type Post = {
  id: number;
  author: User;
  images: string[];
  videos: string[];
  body: string;
  created: Date;
  isLike: boolean;
  likeUser: User;
  likeLength: number;
  commentPreview: Comment[];
  commentLength: number;
  viewCount?: number;
  bookMark?: boolean;
};

`